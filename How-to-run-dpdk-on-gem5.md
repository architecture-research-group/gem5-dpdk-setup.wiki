### Step 1

Clone the application source code and open folder with vscode devcontainer

```
git clone https://github.com/architecture-research-group/gem5-dpdk-setup
```
**Note:**

_If you are running this natively and not using vscode devcontainer, set environment variables `GIT_ROOT` and `RTE_SDK` to the root directory of gem5-dpdk-setup and `$GIT_ROOT/buildroot/packages/dpdk/dpdk-source`, respectively._

### Step 2 

Disk image should have been set up already.  but you can rebuild the disk image by following the steps below:

If you cannot build gem5 disk image in the devcontainer, consider installing multipass and building the disk image there. Once you have multipass installed, start the application to spin up a virtual instance of Ubuntu. Note, this was tested in Apple Silicon (rainier). The current implementation uses buildroot version `2022.02.8`. Ensure to set the environment variables `GIT_ROOT` and `RTE_SDK` appropriately.

```
git clone https://git.busybox.net/buildroot -b 2022.02.8  #skip this command if running in vscode devcontainer
```
```
cd /buildroot
```
```
make BR2_EXTERNAL=$GIT_ROOT/buildroot gem5_defconfig && make
```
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