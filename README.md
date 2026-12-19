# DACE
The Source code for paper *Evolving Generalizable Parallel Algorithm Portfolios via Domain-Agnostic Instance Generation*

This page will tell you how to config the environment for the source code and run it.

## Quick Start

### Setup Environment

#### Python Environment
```shell
conda create -n test_env -q -y python=3.8
conda activate test_env
pip install -r requirements.txt
```

#### Binary Lib compile
```shell
# You need to set the $DACE as the root path of this project
# export DACE="The Path of this project on your server"
# gcc we used is 11.2/11.4
# Install some package by apt
sudo apt install make gcc g++ libeigen3-dev libssl-dev swig git libboost-dev libasio-dev
# Download and install cmake>=3.14
cd $DACE #The root path of the project
wget https://cmake.org/files/v3.22/cmake-3.22.4.tar.gz
tar xf cmake-3.22.4.tar.gz
cd cmake-3.22.4
./bootstrap --parallel=48
make -j 255
sudo make install 

#Download and install pybind11
cd $DACE #The root path of the project
git clone https://github.com/pybind/pybind11.git
cd  pybind11
mkdir build
cd build
cmake ..
make check -j 255
sudo make install

#Download and install Boost
cd $DACE #The root path of the project
wget https://archives.boost.io/release/1.84.0/source/boost_1_84_0.tar.gz
tar xf boost_1_84_0.tar.gz
cd boost_1_84_0
./bootstrap.sh
sudo ./b2 install --prefix=/usr toolset=gcc threading=multi

# Update Dynamic Lib list 
sudo ldconfig
# Build the binary lib
# Modify the Python Environments !!! Important!!!
conda activate test_env

cd $DACE/src/cpp/com_imp/
cmake -DCMAKE_BUILD_TYPE=Release && make
```
#### Runtime Prepare
You need to run the following instructions to download the dataset for compiler arguments optimization.
```shell
ck pull repo:ck-env
ck pull repo:ck-autotuning
ck pull repo:ctuning-programs
ck pull repo:ctuning-datasets-min
```

Create a new dictionary named **/tmp_ck**
```shell
sudo mkdir /tmp_ck
sudo chown -R ${USER} /tmp_ck
```

To avoid the disk I/O block, we recommend that create a memory disk and link it to **/tmp_ck**.
```shell
sudo mount -t tmpfs -o size=32G tmpfs /tmp_ck
```
Then copy the runtime to the **/tmp_ck** dictionary. 
```shell
cp -r ~/CK /tmp_ck
cp -r ~/CK-TOOLS /tmp_ck
cp -r ~/CK/ctuning-programs/program/* /tmp_ck
```

### Dataset
There are 3 problem classes in this repo and 3 of them are generated according to the existing datasets. The datasets of 
complementary influence maximization problem and compiler arguments optimization problem have upload into the folder `data/dataset`.

#### Complementary Influence Maximization Problem
The dataset of Facebook/Wiki/Epinions for Complementary Influence Maximization Problem is located in the folder **data/dataset/com_imp**.

#### Compiler Arguments Optimization problem
The dataset for Compiler Arguments Optimization problem is located in the folder **data/dataset/compiler_args**.

### Set the PYTHONPATH
Set the env_variable PYTHONPATH as: 
```shell
# You need to set the $DACE as the root path of this project
# export DACE="The Path of this project on your server"

export PYTHONPATH=$DACE:$DACE/src
```
While `$DACE` is the root path of this project.

### Generate Problem Instance
Run the `experiment_problem.py` in the `src` path
```shell
cd $DACE/src/experiments
python experiment_problem.py
```


### Construct PAP

#### Build Experts Models for Training Instances

```shell
cd $DACE/src/experiments
python experiment_build_surrogate.py
```

#### Generate Initial Config
```shell
cd $DACE/src/experiments
python generate_initail_cofing_set.py
```

#### Run DACE to train a PAP
```shell
cd $DACE/src/pap
python dace.py --problem_domain contamination_problem --problem_dim 30
python dace.py --problem_domain compiler_args_selection_problem --problem_dim 80 --add_recommend_config_set True
python dace.py --problem_domain com_influence_max_problem --problem_dim 80
```
#### Run CEPS to train a PAP
```shell
cd $DACE/src/pap
python ceps.py --problem_domain contamination_problem --problem_dim 30 --max_parallel_num 300
python ceps.py --problem_domain compiler_args_selection_problem --problem_dim 80 --add_recommend_config_set True --max_parallel_num 300
python ceps.py --problem_domain com_influence_max_problem --problem_dim 80 --max_parallel_num 20
```
#### Run GLOBAL to train a PAP
```shell
cd $DACE/src/pap
python global.py --problem_domain contamination_problem --problem_dim 30 --max_parallel_num 400 --distributed False --config_batch_size 20 --smac_max_try 6400
python global.py --problem_domain compiler_args_selection_problem --problem_dim 80 --max_parallel_num 400 --distributed False --config_batch_size 20 --smac_max_try 6400
python global.py --problem_domain com_influence_max_problem --problem_dim 80 --max_parallel_num 96 --distributed False --config_batch_size 20 --smac_max_try 6400
```

#### Run PARHYDRA to train a PAP
```shell
cd $DACE/src/pap
python parhydra.py --problem_domain contamination_problem --problem_dim 30 --max_parallel_num 300 --distributed False --config_batch_size 20 --smac_max_try 6400
python parhydra.py --problem_domain compiler_args_selection_problem --problem_dim 80 --max_parallel_num 100 --distributed False --config_batch_size 20 --smac_max_try 6400
python parhydra.py --problem_domain com_influence_max_problem --problem_dim 80 --max_parallel_num 96 --distributed False --config_batch_size 20 --smac_max_try 6400
```

### Test Performance for the PAPs


#### Test Performance for DACE and CEPS
Test the performance of the PAP constructed by DACE and CEPS
```shell
cd $DACE/src/experiments
python -u experiment_run_pap.py --method DACE --problem_domain contamination_problem --problem_dim 30 --max_parallel_num 200 --repeat_time 20
python -u experiment_run_pap.py --method CEPS --problem_domain contamination_problem --problem_dim 30 --max_parallel_num 200 --repeat_time 20
```

#### Test Performance for Other Baselines
```shell
cd $DACE/src/experiments
python -u experiment_run_default_pap.py --repeat_time 20
```
#### Statistic Performance Result
```shell
cd $DACE/src/experiments
python experiment_test_result.py
```
### Instance Visualization

#### Run $\text{DACE}_{NoReg}$ and Get Generated Instances
```shell
cd $DACE/src/pap
python dace_no_reg.py --problem_domain contamination_problem --problem_dim 30
python dace_no_reg.py --problem_domain compiler_args_selection_problem --problem_dim 80 --add_recommend_config_set True
python dace_no_reg.py --problem_domain com_influence_max_problem --problem_dim 80
```

#### Run Visualization
```shell
cd $DACE/src/experiments
python experiment_vis.py
```

## Distributed Computation

You can run some experiments in distributed mode, such as training PAP, evaluating performance on test set for DACE and CEPS.

In `src/pap/ceps.py`, `src/pap/global.py`, `src/pap/parhydra.py`, `src/experiments/experiment_run_pap.py`, you can run the code in distributed by add a script parameter `"--distributed true"`. And then, you need to start the evaluator script on the machines in cluster:
```shell
cd $DACE/src/distribution
python -u start_evaluator.py --pap $PAP_TYPE --max_parallel_num $PARALLEL_NUM --server_host $IP_ADDRESS
```
`$PAP_TYPE` has two candidate value `ceps` and `base`, `ceps` used in the PAP construction process of CEPS, and `base` used in the performance evaluation process. 

`$PARALLEL_NUM` is the num of the evaluation process in parallel.

`$IP_ADDRESS` is the ip address of the master machine that run the script with parameter `"--distributed true"`. 

For example, I want to Run CEPS to train a PAP on compiler args optimization problem in distributed mode.

Firstly, run the `ceps.py` on a machine with ip address `172.18.18.18`
```shell
cd $DACE/src/pap
python ceps.py --problem_domain compiler_args_selection_problem --problem_dim 80 --add_recommend_config_set True --max_parallel_num 300 --distributed true
```
Then, on each machines in your cluster:
```shell
cd $DACE/src/distribution
python -u start_evaluator.py --pap ceps --max_parallel_num 300 --server_host "172.18.18.18"
```

## Configuration selection fix and updated results for GLOBAL and PARHYDRA

During a code review, we found that our implementations of two baseline methods, GLOBAL and PARHYDRA, did not guarantee the selection of the best-performing configurations encountered during the SMAC search. DACE and CEPS already ensured this. We corrected the issue, reran the experiments for GLOBAL and PARHYDRA, and updated the results accordingly.

### Solution quality on unseen test instances

We evaluated the constructed parallel algorithm portfolios (PAPs) on three problem classes, namely complementary influence maximization (CIMP), compiler argument optimization (CAOP), and contamination control (CCP). Each test set contains 50 instances, and each PAP was evaluated 20 times per instance. The table reports the **mean ± standard deviation** of the average normalized solution quality across instances. **Higher is better.**

The table shows the original and current scores side by side for GLOBAL and PARHYDRA, the only methods whose results changed.

| Test set | DACE | CEPS | GLOBAL (Original) | GLOBAL (Current) | PARHYDRA (Original) | PARHYDRA (Current) | BRKGA-PAP | SMARTEST-PAP |
| :------: | :---: | :---: | :---------------: | :--------------: | :-----------------: | :----------------: | :-------: | :----------: |
| CIMP 80D | **1.0722 ±0.0971** | 1.0621 ±0.0870 | 0.9162 ±0.0822 | 0.9905 ±0.0721 | 0.9241 ±0.0782 | 1.0380 ±0.0785 | 1.0587 ±0.0885 | — |
| CIMP 100D | **1.0833 ±0.0663** | 1.0804 ±0.0720† | 0.9311 ±0.0477 | 1.0105 ±0.0251 | 0.9357 ±0.0471 | 1.0542 ±0.0498 | 1.0724 ±0.0578 | — |
| CAOP 80D | **1.0002 ±0.0017** | 0.9994 ±0.0016 | 0.9903 ±0.0072 | 0.9965 ±0.0208 | 0.9959 ±0.0041 | 0.9987 ±0.0021 | 1.0000 ±0.0014 | 0.9989 ±0.0016 |
| CAOP 100D | **1.0019 ±0.0026** | 0.9996 ±0.0022 | 0.9848 ±0.0087 | 0.9967 ±0.0075 | 0.9926 ±0.0050 | 0.9987 ±0.0024 | 1.0010 ±0.0021 | 0.9997 ±0.0023 |
| CCP 30D | **1.0523 ±0.0267** | 1.0395 ±0.0256 | 0.9001 ±0.0219 | 1.0268 ±0.0258 | 0.9249 ±0.0215 | 1.0225 ±0.0243 | 1.0349 ±0.0253 | — |
| CCP 40D | **1.0777 ±0.0249** | 1.0640 ±0.0229 | 0.8942 ±0.0196 | 1.0535 ±0.0242 | 0.9231 ±0.0206 | 1.0432 ±0.0219 | 1.0479 ±0.0228 | — |

**Bold** marks the highest mean in each row. The dagger (†) marks the only result that did not differ significantly from DACE in the Wilcoxon signed-rank test (α = 0.05). We evaluated SMARTEST-PAP only on CAOP.

Both GLOBAL and PARHYDRA improved on all six test sets. **However, DACE and CEPS still achieved higher mean scores than both baselines on every test set.** Both baselines also generally performed worse than BRKGA-PAP, a portfolio manually constructed using recommended BRKGA configurations. The only exception was GLOBAL on 40-dimensional CCP.

**These updated results support the original conclusions of our paper.**

**Additional update.** Following these experiments, we also corrected how we call SMAC.
