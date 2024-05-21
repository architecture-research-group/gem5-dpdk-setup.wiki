### Step 1

Clone the gem5-dpdk-setup directory on both test node and drive node

```
git clone https://github.com/architecture-research-group/gem5-dpdk-setup
```
* _**`On the test node:`**_
   ```
   cd dpdk-pktgen-build/exp/testpmd
   ```
* _**`On the drive node:`**_

   ```
   cd dpdk-pktgen-build/exp/pktgen
   ```
### Step 2
Generate the configs to be run from pktgen. 

#### Step 2a
Create a .txt file in the format `_packet-size<tab/space>bandwidth<tab/space>time-to-run_` (Take a look at [configs-test.txt](https://github.com/architecture-research-group/gem5-dpdk-setup/blob/main/dpdk-pktgen-build/exp/testpmd/configs-test.txt) for example). This file must be available at both test node (in `exp/testpmd` directory) and drive node (`exp/pktgen` directory).


#### Step 2b

On the **`drive node`**, add the new config.txt file by modifying line 17 in run.sh

![image](https://github.com/architecture-research-group/gem5-dpdk-setup/assets/103617993/d437b350-9092-46bd-af97-35918f955dcc)

#### Step 2c
Execute run.sh to generate the .txt files in the `cfgs` directory that will be read by pktgen during packet transmission phase.
```
./run.sh
```
* The .txt files in cfgs directory contains the commands to be run in pktgen. run.sh uses cfg_gen.sh to generate the commands. You can change the timing to suit your needs!
![image](https://github.com/architecture-research-group/gem5-dpdk-setup/assets/103617993/0095598b-876d-40a0-ac3a-91f678839396)

* Running `ls cfgs`, you will see:
![image](https://github.com/architecture-research-group/gem5-dpdk-setup/assets/103617993/47ba8e84-f068-4b54-b274-151c976e6849)


### Step 3
On **`test node`**, update `run.sh` with the remote servers IP, password, etc. Play with the script to see how it works! Then, simply run from `exp/testpmd` directory:
```
./run.sh
```

* You must update line 46 to correspond with the configs.txt fileyou want to run in the remote drive node

![image](https://github.com/architecture-research-group/gem5-dpdk-setup/assets/103617993/fca3b5e5-86d9-4317-9356-c922ca6bcd48)

This script `(run.sh)` running on the test node:
* Logs into the remote server (or drive node)
* Executes pktgen application
* Executes dpdk (eg. testpmd, touchfwd, touchdrop, rxptx etc.). Modify line 40 in run.sh as follows:
![image](https://github.com/architecture-research-group/gem5-dpdk-setup/assets/103617993/5fc8b68e-73c1-46ea-b2a1-c3dd592cebe6)
  * **testpmd**: `--forward-mode=macswap`
  * **touchfwd**: `--forward-mode=macswap --forward-mode=touchfwd`
  * **touchdrop**: `--forward-mode=macswap --forward-mode=rxonly` 
  * **rxptx**: `--forward-mode=macswap --forward-mode=rxptx --proc_times=$j`
* Records the value in a separate directory (You should create the result directory before executing run.sh)


### Step 4

For profiling using perf, uncomment the run.sh script and enter the counters you are interested in collecting

![image](https://github.com/architecture-research-group/gem5-dpdk-setup/assets/103617993/e74f3b34-b5d6-448f-a15a-39129d0fa0d3)

### Step 5
After pktgen and dpdk application is complete, the result is stored in the directory you specified. Next, drop rate can be calculated by running the droprate.sh script. Modify droprate.sh appropriately and execute:

```
./droprate.sh
```
_`Typically, variability in result due to noise in real-system can be alleviated by running each configuration multiple times. droprate.sh helps extract the droprate from multiple runs.`_