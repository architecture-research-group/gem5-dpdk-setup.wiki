### Step 1

Clone the application source code and open folder with vscode devcontainer

```
git clone https://github.com/architecture-research-group/gem5-dpdk-setup
```
**Note:**

_If you are running this natively and not using vscode devcontainer, set environment variables `GIT_ROOT` and `RTE_SDK` to the root directory of gem5-dpdk-setup and `$GIT_ROOT/buildroot/packages/dpdk/dpdk-source`, respectively._

### Step 2 

The current implementation uses buildroot version `2022.02.8`. Ensure to set the environment variables `GIT_ROOT` and `RTE_SDK` appropriately.

Disk image should have been set up already. If you need to add new benchmarks or applications, rebuild the disk image:

#### Using a vscode devcontainer
***

* **step2a**: change directory to the pre-installed buildroot-2022.02.8 directory in the devcontainer
```
cd /buildroot
```
* **step2b**: add new package to the buildroot diskimage. This can be done by following the buildroot manual ([chapter 18](https://buildroot.org/downloads/manual/manual.pdf))
  * Add new package source to `$GIT_ROOT/buildroot/package dir`
  * Next, modify `$GIT_ROOT/buildroot/Config.in` and `$GIT_ROOT/buildroot/configs/gem5_defconfig` appropriately

* **step2c**: after adding new package, make the disk image
```
make BR2_EXTERNAL=$GIT_ROOT/buildroot gem5_defconfig && make
```
* **step2d**: copy the created disk image to the `$GIT_ROOT` directory 
```
cp /buildroot/output/images/vmlinux $GIT_ROOT/resources/ && cp /buildroot/output/images/rootfs.ext2 $GIT_ROOT/resources/ 
```
#### Using native liinux
***

_If you cannot build gem5 disk image in the devcontainer, you consider installing [multipass](https://multipass.run/) and building the disk image there. Once you have multipass installed, start the application to spin up a virtual instance of Ubuntu._

* **step2a**: clone buildroot source

```
git clone https://git.busybox.net/buildroot -b 2022.02.8  #skip this command if running in vscode devcontainer
```
* **step2b**: change directory to the newly-installed buildroot-2022.02.8 directory
```
cd buildroot
```
* **step2c**: add new package to the buildroot diskimage. This can be done by following the buildroot manual ([chapter 18](https://buildroot.org/downloads/manual/manual.pdf))
  * `Add new package source to $GIT_ROOT/buildroot/package dir`
  * `Next, modify $GIT_ROOT/buildroot/Config.in and $GIT_ROOT/buildroot/configs/gem5_defconfig appropriately`

* **step2d**: after adding new package, make the disk image
```
make BR2_EXTERNAL=$GIT_ROOT/buildroot gem5_defconfig && make
```
* **step2e**: copy the created disk image to the `$GIT_ROOT` directory 
```
cp /buildroot/output/images/vmlinux $GIT_ROOT/resources/ && cp /buildroot/output/images/rootfs.ext2 $GIT_ROOT/resources/ 
```

### Step 3

Update l2fwd-ckp.sh to model the target system and take checkpoint with the appropriate guest scripts. This will take two checkpoints, one after booting Linux, and another after starting DPDK.

_**`To take checkpoint for running l2fwd on gem5 use:`**_
```
./l2fwd-ckp.sh --take-checkpoint --num-nics 1 --script dpdk-l2fwd.sh
```
_**`To take checkpoint for running l2fwd-touchfwd on gem5 use:`**_
```
./l2fwd-ckp.sh --take-checkpoint --num-nics 1 --script dpdk-l2fwd-touchfwd.sh
```
_**`To take checkpoint for running l2fwd-touchdrop on gem5 use:`**_
```
./l2fwd-ckp.sh --take-checkpoint --num-nics 1 --script dpdk-l2fwd-touchdrop.sh
```
_**`To take checkpoint for running testpmd on gem5 use:`**_
```
./l2fwd-ckp.sh --take-checkpoint --num-nics 1 --script dpdk-testpmd.sh
```
_**`To take checkpoint for running testpmd-touchfwd on gem5 use:`**_
```
./l2fwd-ckp.sh --take-checkpoint --num-nics 1 --script dpdk-testpmd-touchfwd.sh
```
_**`To take checkpoint for running testpmd-touchdrop on gem5 use:`**_
```
./l2fwd-ckp.sh --take-checkpoint --num-nics 1 --script dpdk-testpmd-touchdrop.sh
```

### Step 4

Run a simulation and read relevant stats

This implementation has support for up to 1518B packet size.

_**`To run testpmd to find maximum sustainable bandwidth (eg. starting at 1Gbps) use:`**_
```
./l2fwd-ckp.sh --loadgen-find-bw --num-nics 1 --script dpdk-testpmd.sh --packet-rate 2150768 --packet-size 64
```
_**`To run testpmd at constant rate (eg. 10Gbps) use:`**_
```
./l2fwd-ckp.sh --num-nics 1 --script dpdk-testpmd.sh --packet-rate $((2150768*10)) --packet-size 64
```