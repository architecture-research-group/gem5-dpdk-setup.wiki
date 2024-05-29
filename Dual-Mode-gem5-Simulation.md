
![image](https://github.com/architecture-research-group/gem5-dpdk-setup/assets/103617993/16da2a61-c4e6-40a6-8d07-ac8a455281f6)

### Step 1

Clone the application source code and open folder with vscode devcontainer

```
git clone https://github.com/architecture-research-group/gem5-dpdk-setup
```
```
git lfs install
```
- download the arm bootloader `boot.arm64`, kernel image `vmlinux`, and disk image `rootfs.ext2` ([Find here](https://kansas-my.sharepoint.com/:f:/g/personal/m258a886_home_ku_edu/EheTsInu9o5AoCOuWL6-2QABOPUMmlV6vDP0Li7WSanOUQ?e=efhqXU)) to `resources-dpdk` directory.
- If you are running this natively and not using vscode devcontainer, set environment variables `GIT_ROOT` and `RTE_SDK` to the root directory of gem5-dpdk-setup and `$GIT_ROOT/buildroot/packages/dpdk/dpdk-source`, respectively.

### Step 2 

The current implementation uses buildroot version `2022.02.8`. Ensure to set the environment variables `GIT_ROOT` and `RTE_SDK` appropriately.

Disk image should have been set up already. If you need to add new benchmarks or applications, rebuild the disk image:

#### Using a vscode devcontainer
***

* **step2a**: change directory to the pre-installed buildroot-2022.02.8 directory in the devcontainer
   ```
   cd /buildroot
   ```
    ![image](https://github.com/architecture-research-group/gem5-dpdk-setup/assets/103617993/324385b4-c6e4-403d-91e1-cfce9b5859b2)
* **step2b**: add new package to the buildroot diskimage. This can be done by following the buildroot manual ([chapter 18](https://buildroot.org/downloads/manual/manual.pdf))
  * Add new package source to `$GIT_ROOT/buildroot/package` directory

  * Update `$GIT_ROOT/buildroot/configs/gem5_defconfig` with the new package   
    ![image](https://github.com/architecture-research-group/gem5-dpdk-setup/assets/103617993/a2c69513-c313-4685-bfd9-7ce8c46f38fb)

  * Update `$GIT_ROOT/buildroot/Config.in` with the path to the Config.ini of the new package
    ![image](https://github.com/architecture-research-group/gem5-dpdk-setup/assets/103617993/bd1deeb4-6afa-4b1e-ad6a-399e318b64d1)

* **step2c**: after adding new package, make the disk image by executing
   ```
   make BR2_EXTERNAL=$GIT_ROOT/buildroot gem5_defconfig && make -j$(nproc)
   ```
* **step2d**: copy the created disk image to the `$GIT_ROOT/resources-dpdk` directory 
   ```
   cp /buildroot/output/images/vmlinux $GIT_ROOT/resources-dpdk/ && cp /buildroot/output/images/rootfs.ext2 $GIT_ROOT/resources-dpdk/ 
   ```
#### Using native liinux
***

_If you cannot build gem5 disk image in the devcontainer, you may consider using native linux or installing [multipass](https://multipass.run/) on a Apple MacBook and building the disk image there. Once you have multipass installed, use `multipass run` to start a virtual instance of Ubuntu._

* **step2a**: clone buildroot source

   ```
   git clone https://git.busybox.net/buildroot -b 2022.02.8  #skip this command if running in vscode devcontainer
   ```     
* **step2b**: change directory to the newly-installed buildroot-2022.02.8 directory
   ```
   cd buildroot
   ```
* **step2c**: add new package to the buildroot disk image. This can be done by following the buildroot manual ([chapter 18](https://buildroot.org/downloads/manual/manual.pdf))
  * Add new package source to `$GIT_ROOT/buildroot/package dir`
  * Next, modify `$GIT_ROOT/buildroot/Config.in` and `$GIT_ROOT/buildroot/configs/gem5_defconfig` appropriately

* **step2d**: after adding new package, make the disk image
   ```
   make BR2_EXTERNAL=$GIT_ROOT/buildroot gem5_defconfig && make -j$(nproc)
   ```
* **step2e**: Two files generated in `/buildroot/output` are needed (`vmlinux` and `rootfs.ext2`). Copy them to the `$GIT_ROOT/resources-dpdk` directory 
   ```
   cp /buildroot/output/images/vmlinux $GIT_ROOT/resources-dpdk/ && cp /buildroot/output/images/rootfs.ext2 $GIT_ROOT/resources-dpdk/ 
   ```

### Step 3

Begin gem5 simulation by taking checkpoints. _**`Three(3)`**_, _**`Four(4)`**_ and _**`Five(5)`**_ checkpoints are taken when you execute [run-dual-kernel.sh](https://github.com/architecture-research-group/gem5-dpdk-setup/blob/main/run-scripts/memcached-kernel.sh), [run-dual-dpdk.sh](https://github.com/architecture-research-group/gem5-dpdk-setup/blob/main/run-scripts/memcached-dpdk.sh), and [run-dual.sh](https://github.com/architecture-research-group/gem5-dpdk-setup/blob/main/run-scripts/run-dual.sh),  respectively.

#### iPerf (3 checkpoints required):
  * _**`Two`**_ after booting Linux on both the [drive node](https://github.com/architecture-research-group/gem5-dpdk-setup/blob/main/guest-scripts/iPerf-128.sh) and [test node](https://github.com/architecture-research-group/gem5-dpdk-setup/blob/main/guest-scripts/iperf-1.sh). 
  * _**`one`**_ on the drive node after iPerf server has started and iPerf client is about to begin throughput measurement. 

![image](https://github.com/architecture-research-group/gem5-dpdk-setup/assets/103617993/5414f6ff-ef05-40d1-b487-57964ada92ab)

_**`Taking checkpoints for iPerf using 128B packet:`**_
```
./run-dual.sh --take-checkpoint --num-nics 1 --script iperf-1.sh --drivenode-script iperf-128.sh --freq 3GHz
```
_**`Taking checkpoints for iPerf using 256B packet:`**_
```
./run-dual.sh --take-checkpoint --num-nics 1 --script iperf-1.sh --drivenode-script iperf-256.sh --freq 3GHz
```
_**`Taking checkpoints for iPerf using 512B packet:`**_
```
./run-dual.sh --take-checkpoint --num-nics 1 --script iperf-1.sh --drivenode-script iperf-512.sh --freq 3GHz
```
_**`Taking checkpoints for iPerf using 1024B packet:`**_
```
./run-dual.sh --take-checkpoint --num-nics 1 --script iperf-1.sh --drivenode-script iperf-1024.sh --freq 3GHz
```
_**`Taking checkpoints for iPerf using 1518B packet:`**_
```
./run-dual.sh --take-checkpoint --num-nics 1 --script iperf-1.sh --drivenode-script iperf-1518.sh --freq 3GHz
```

#### memcachedKernel (4 checkpoints required):
  * _**`Two`**_ after booting Linux on both the [drive node](https://github.com/architecture-research-group/gem5-dpdk-setup/blob/main/guest-scripts/memcached_client_kernel.sh) and [test node](https://github.com/architecture-research-group/gem5-dpdk-setup/blob/main/guest-scripts/memcached_kernel_dual.sh). 
  * _**`one`**_ on the drive node after generating the dataset (keys and values) in the memcached_client_kernel application. 
  * _**`one`**_ in the drive node after the generated dataset is used to warm up the memcached server running in the test node.

_**`Taking checkpoints for memcachedKernel:`**_

![image](https://github.com/architecture-research-group/gem5-dpdk-setup/assets/103617993/dbb86df0-bf67-4c59-b3a3-e7f0a03623f4)

```
./run-dual-kernel.sh --take-checkpoint --num-nics 1 --script memcached_kernel_dual.sh --drivenode-script memcached_client_kernel.sh --freq 3GHz
```

#### memcachedDPDK (5 checkpoints required):
  * _**`Two`**_ after booting Linux on both the [drive node](https://github.com/architecture-research-group/gem5-dpdk-setup/blob/main/guest-scripts/memcached_client_dpdk.sh) and [test node](https://github.com/architecture-research-group/gem5-dpdk-setup/blob/main/guest-scripts/memcached_kernel_dual.sh). 
  * _**`one`**_ after starting the memcachedDPDK server application on the testnode. 
  * _**`one`**_ on the drive node after generating the dataset (keys and values) in the memcached_client_kernel application. 
  * _**`one`**_ in the drive node after the generated dataset is used to warm up the memcached server running in the test node.

_**`Taking checkpoints for memcahedDPDK:`**_

![image](https://github.com/architecture-research-group/gem5-dpdk-setup/assets/103617993/9802fc2a-b47d-4015-95d3-ca66f5cbc7b3)

```
./run-dual-dpdk.sh --take-checkpoint --num-nics 1 --script memcached_dpdk.sh --drivenode-script memcached_client_dpdk.sh --freq 3GHz
```

### Step 4

Now, all checkpoints are taken. Next, we launch iPerf, memcachedKernel and memcachedDPDK in run phase by restoring from the 3rd, 4th & 5th checkpoint, respectively.

_**`Measure achievable kernel bandwidth using iPerf (eg. using 1518B packets):`**_

![image](https://github.com/architecture-research-group/gem5-dpdk-setup/assets/103617993/0c082494-7bf0-4c37-b198-37c002af93d5)

```
./run-dual.sh --num-nics 1 --script iperf-1.sh --drivenode-script iperf-1518.sh --freq 3GHz
```

_**`Load memcachedKernel server with request:`**_

![image](https://github.com/architecture-research-group/gem5-dpdk-setup/assets/103617993/2979b0ec-1537-4644-902a-b31e1c8cdc68)

```
./run-dual-kernel.sh --num-nics 1 --script memcached_kernel_dual.sh --drivenode-script memcached_client_kernel.sh --freq 3GHz
```

_**`Load memcachedDPDK server with request:`**_

![image](https://github.com/architecture-research-group/gem5-dpdk-setup/assets/103617993/f4347ba2-4bb9-4a82-b139-e558b769dce3)

```
./run-dual-dpdk.sh --num-nics 1 --script memcached_dpdk.sh --drivenode-script memcached_client_dpdk.sh --freq 3GHz
```