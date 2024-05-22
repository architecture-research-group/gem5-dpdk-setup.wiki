
![image](https://github.com/architecture-research-group/gem5-dpdk-setup/assets/103617993/16da2a61-c4e6-40a6-8d07-ac8a455281f6)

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

### Step 5

Begin gem5 simulation by taking checkpoints. _**`Four(4)`**_ and _**`Five(5)`**_ checkpoints are taken when you execute [run-dual-kernel.sh](https://github.com/architecture-research-group/gem5-dpdk-setup/blob/main/run-scripts/memcached-kernel.sh) and [run-dual-dpdk.sh](https://github.com/architecture-research-group/gem5-dpdk-setup/blob/main/run-scripts/memcached-dpdk.sh), respectively.

#### memcachedKernel (4 checkpoints required):
  * _**`Two`**_ after booting Linux on both the drive node and test node. 
  * _**`one`**_ on the drive node after generating the dataset (keys and values) in the memcached_client_kernel application. 
  * _**`one`**_ in the drive node after the generated dataset is used to warm up the memcached server running in the test node.

_**`Taking checkpoints for memcachedKernel:`**_

![image](https://github.com/architecture-research-group/gem5-dpdk-setup/assets/103617993/08fd58a2-b8c7-4d11-b51e-19a1edd8afde)

```
./run-dual-kernel.sh --take-checkpoint --num-nics 1 --script memcached_kernel_dual.sh --drivenode-script memcached_client_kernel.sh --freq 3GHz
```

#### memcachedDPDK (5 checkpoints required):
  * _**`Two`**_ after booting Linux on both the drive node and test node. 
  * _**`one`**_ after starting the memcachedDPDK server application on the testnode. 
  * _**`one`**_ on the drive node after generating the dataset (keys and values) in the memcached_client_kernel application. 
  * _**`one`**_ in the drive node after the generated dataset is used to warm up the memcached server running in the test node.

_**`Taking checkpoints for memcahedDPDK:`**_

![image](https://github.com/architecture-research-group/gem5-dpdk-setup/assets/103617993/abbf2660-232f-4166-87fc-0d2a39ed6267)

```
./run-dual-dpdk.sh --take-checkpoint --num-nics 1 --script memcached_dpdk.sh --drivenode-script memcached_client_dpdk.sh --freq 3GHz
```

### Step 5
After two checkpoints, we take one more checkpoint. Warm up the memcached server using the key-value traces collected from real-system. Comment previous line for _**`CONFIGARGS`**_

_**`Warm up memcachedKernel server:`**_

![image](https://github.com/architecture-research-group/gem5-dpdk-setup/assets/103617993/ebe66c2c-79a6-4cd3-953b-2815334ef03c)

```
./memcached-kernel.sh --take-checkpoint --num-nics 1 --script memcached_kernel.sh --l2-size 1MB --freq 3GHz
```

_**`Warm up memcachedDPDK server:`**_

![image](https://github.com/architecture-research-group/gem5-dpdk-setup/assets/103617993/4090d181-5314-4596-9b86-6d30675f2c98)

```
./memcached-dpdk.sh --take-checkpoint --num-nics 1 --script memcached_dpdk.sh --l2-size 1MB --freq 3GHz
```

### Step 6

Now, three checkpoints are taken. Next, we launch memcachedKernel and memcachedDPDK in run phase by restoring from the 3rd checkpoint.

_**`Load memcachedKernel server with request:`**_

![image](https://github.com/architecture-research-group/gem5-dpdk-setup/assets/103617993/d5c8c767-7a33-4802-b152-4a3a37735665)

```
./memcached-kernel.sh --num-nics 1 --script memcached_kernel.sh --packet-rate 10000 --l2-size 1MB --freq 3GHz
```

_**`Load memcachedDPDK server with request:`**_

![image](https://github.com/architecture-research-group/gem5-dpdk-setup/assets/103617993/6a2024ac-22fd-4072-ac0d-0be733a1c04c)

```
./memcached-dpdk.sh --num-nics 1 --script memcached_dpdk.sh --packet-rate 200000 --l2-size 1MB --freq 3GHz
```