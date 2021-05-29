With the distributed computing Python package Ray, we can deploy SuPerRod to a cluster system to live up the full performance of available computation resource. You don't need any modification to the original scripts. All you need is to write a head python script to start your model run, since you will not be allowed to submit a job that opens up a GUI frame when running jobs on a cluster system.
The head python script has been finished and ready to use. I tested this script on our university HPC system (slurm workload manager system).
The following is the full python script ready to use.
```python
import numpy as np 
import sys, os
import copy 
try:
    from . import locate_path
except:
    import locate_path
script_path = locate_path.module_path_locator()
DaFy_path = os.path.dirname(os.path.dirname(script_path))
sys.path.append(DaFy_path)
sys.path.append(os.path.join(DaFy_path,'dump_files'))
sys.path.append(os.path.join(DaFy_path,'EnginePool'))
sys.path.append(os.path.join(DaFy_path,'FilterPool'))
sys.path.append(os.path.join(DaFy_path,'util'))
sys.path.append(os.path.join(DaFy_path,'projects'))
import diffev
from diffev import fit_model_NLLS
from fom_funcs import *
import parameters
import data_superrod as data
import model
import solvergui

#uncomment the following lines if used with slurm bash script
'''
import ray
ray.shutdown()
diffev._cpu_count = int(sys.argv[2])
redis_password = sys.argv[1]
ray.init(address=os.environ["ip_head"], _redis_password=redis_password)
'''

#provide the folder where all model files (*.rod) are stored
folder_holding_model_files = os.path.join(DaFy_path,"examples/hematite_rcut_AD/test_batch")
#folder_holding_model_files = "/User/cqiu/app/DaFy/examples/Cu100_CO2_EC/test_batch"
def obtain_rod_files(folder):
    '''
    load all rod files(*.rod) located in a selected folder
    '''
    files = []
    for file in os.listdir(folder):
        if file.endswith('.rod'):
            files.append(os.path.join(folder,file))
    return files

def get_data_type_tag(model):
    condition_raxs = model.data.ctr_data_all[:,-1]>=100
    return list(set(model.data.ctr_data_all[condition_raxs][:,-1])),list(set(model.data.ctr_data_all[:,-1]))

def set_model(model, raxs_index, raxs_index_in_all_datasets):
    for i in range(len(model.data)):
        if i!=raxs_index_in_all_datasets:
            model.data[i].use = False
        else:
            model.data[i].use = True
    for i in range(len(model.parameters.data)):
        if model.parameters.data[i][0] in [f"rgh_raxs.setA_{raxs_index+1}",f"rgh_raxs.setP_{raxs_index+1}",f"rgh_raxs.setA{raxs_index+1}",f"rgh_raxs.setB{raxs_index+1}",f"rgh_raxs.setC{raxs_index+1}"]:
            model.parameters.data[i][2] = True
        else:
            model.parameters.data[i][2] = False
    return model

#partial set, add as many as you want
#key is the set funcs defined in /.../DaFy/EnginePool/diffev.py
#values are the associated value to be set
solver_settings = {
                   "set_pop_mult":False,
                   "set_pop_size":200,
                   "set_max_generations":2000,
                   "set_autosave_interval":50
                  }

RAXS_FIT = False
model = model.Model()
solver = solvergui.SolverController(model)

for each_file in obtain_rod_files(folder_holding_model_files):
    print(f"Loading file:{each_file}")
    model.load(each_file)
    model.apply_addition_to_optimizer(solver.optimizer)
    #set mask points
    for each in model.data_original:
        if not hasattr(each,'mask'):
            each.mask = np.array([True]*len(each.x))
    for each in model.data:
        if not hasattr(each,'mask'):
            each.mask = np.array([True]*len(each.x))
    #Update the following using solver_settings defined above
    for key, val in solver_settings.items():
        getattr(solver.optimizer,key)(val)
    #update mask info
    model.data = copy.deepcopy(model.data_original)
    [each.apply_mask() for each in model.data]
    if RAXS_FIT:
        raxs_tag, all_tag = get_data_type_tag(model)
        for i in range(len(raxs_tag)):
            model = set_model(model, int(raxs_tag[i]-100), all_tag.index(raxs_tag[i]))
            #simulate the model first
            print('Starting the RAXS fit, trial {} of {} trials in total'.format(i, len(raxs_tag)))
            print("Simulating the model now ...")
            model.simulate()
            print("Start the fit...")
            solver.StartFit()
            model.save(each_file)
    else:
        #simulate the model first
        print("Simulating the model now ...")
        model.simulate()
        print("Start the fit...")
        solver.StartFit()
``` 
You will need to uncomment the first five commented lines. And the folder where you save your to-run model files. Also the population size and generation size can be change in the `solver_settings`.
This python script file should be placed in the folder of 'DaFy/projects/superrod'.
The associated pbs code for job submission is as follows.
```bash
#!/bin/bash

# THIS FILE IS GENERATED BY AUTOMATION SCRIPT! PLEASE REFER TO ORIGINAL SCRIPT!
# THIS FILE IS MODIFIED AUTOMATICALLY FROM TEMPLATE AND SHOULD BE RUNNABLE!

#SBATCH --partition=cluster
#SBATCH --job-name=test_0218-1620
#SBATCH --output=test_0218-1620.log
#SBATCH --time=0:30:60

#SBATCH -e slurm-%j.err
#SBATCH -o slurm-%j.out

### This script works for any number of nodes, Ray will find and manage all resources
#SBATCH --nodes=2
#SBATCH --exclusive

### Give all resources to a single Ray task, ray can manage the resources internally
#SBATCH --ntasks-per-node=1
#SBATCH --cpus-per-task=32
#SBATCH --gpus-per-task=0

# Load modules or your own conda environment here
# module load pytorch/v1.4.0-gpu
# conda activate {{CONDA_ENV}}
let "worker_num=(${SLURM_NTASKS} - 1)"

# Define the total number of CPU cores available to ray
let "total_cores=$((worker_num*SLURM_CPUS_PER_TASK))"

echo $total_cores

################# DON NOT CHANGE THINGS HERE UNLESS YOU KNOW WHAT YOU ARE DOING ###############
# This script is a modification to the implementation suggest by gregSchwartz18 here:
# https://github.com/ray-project/ray/issues/826#issuecomment-522116599
redis_password=$(uuidgen)
export redis_password

nodes=$(scontrol show hostnames $SLURM_JOB_NODELIST) # Getting the node names
nodes_array=($nodes)

node_1=${nodes_array[0]}
ip=$(srun --nodes=1 --ntasks=1 -w $node_1 hostname --ip-address) # making redis-address

if [[ $ip == *" "* ]]; then
  IFS=' ' read -ra ADDR <<<"$ip"
  if [[ ${#ADDR[0]} > 16 ]]; then
    ip=${ADDR[1]}
  else
    ip=${ADDR[0]}
  fi
  echo "We detect space in ip! You are using IPV6 address. We split the IPV4 address as $ip"
fi

port=6379
ip_head=$ip:$port
export ip_head
echo "IP Head: $ip_head"

echo "STARTING HEAD at $node_1"
# srun --nodes=1 --ntasks=1 -w $node_1 start-head.sh $ip $redis_password &
srun --nodes=1 --ntasks=1 -w $node_1 \
  ray start --head --node-ip-address=$ip --port=6379 --redis-password=$redis_password --block &
sleep 30

worker_num=$(($SLURM_JOB_NUM_NODES - 1)) #number of nodes other than the head node
for ((i = 1; i <= $worker_num; i++)); do
  node_i=${nodes_array[$i]}
  echo "STARTING WORKER $i at $node_i"
  srun --nodes=1 --ntasks=1 -w $node_i ray start --address $ip_head --redis-password=$redis_password --block &
  echo "This is just a test line"
  sleep 5
done

##############################################################################################

#### call your code below
#python $HOME/DaFy/projects/superrod/ray_cluster_test.py 10& 
python -u $HOME/DaFy/projects/superrod/run_models_on_cluster.py $redis_password 40 # Pass the total number of allocated CPUs
```
Change the requested resource (num of cores and total run time) accordingly.