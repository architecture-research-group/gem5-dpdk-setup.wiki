### Step 1

Clone the gem5-dpdk-setup dir on both test node and drive node

```
git clone https://github.com/architecture-research-group/gem5-dpdk-setup
```
* On the test node:
```
cd dpdk-pktgen-build/exp/testpmd
```
* On the drive node:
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
Execute run.sh generate the .txt files that will be read by pktgen during packet transmission phase.
```
./run.sh
```

### Step 3
On **`test node`**, update `run.sh` with the remote servers IP, password, 