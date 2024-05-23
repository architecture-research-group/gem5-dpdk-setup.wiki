## In gem5, memcachedKernel and memcachedDPDK can only be run using EtherLoadGen in [trace mode](https://github.com/architecture-research-group/gem5-dpdk-setup/wiki/gem5-EtherLoadGen-Model#in-trace-mode-three-key-steps-are-required).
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
Collect packet traces (`.pcap` file) and set up guest scripts. This involves the following steps:
  * Follow instructions for collecting traces with real system [here](https://github.com/architecture-research-group/gem5-dpdk-setup/wiki/How-to-run-memcached-on-real-system#step-6)
  * Update [memcached_kernel.sh](https://github.com/architecture-research-group/gem5-dpdk-setup/blob/main/guest-scripts/memcached_kernel.sh), so the IP address of the simulated test node matches the source IP address of the real system server (`line 3`), and the IP Address of EtherLoadGen matches the destination IP address of the real system client (`line 6`) used when collecting the trace.

     ![image](https://github.com/architecture-research-group/gem5-dpdk-setup/assets/103617993/a564c669-2386-4538-9043-fda9295219de)
  
  **_`This snippet shows the guest script to be executed on the simulated test node in gem5 when running memcachedKernel`_**
  * memcachedDPDK uses MAC address for forwarding decision, so it doesn't require updates to [memcached_dpdk.sh](https://github.com/architecture-research-group/gem5-dpdk-setup/blob/main/guest-scripts/memcached_dpdk.sh)

     ![image](https://github.com/architecture-research-group/gem5-dpdk-setup/assets/103617993/c8a58f06-86bb-4b33-8ad7-bb204e608599)

  **_`This snippet shows the guest script to be executed on the simulated test node in gem5 when running memcachedDPDK`_**


### Step 4

Begin gem5 simulation by taking checkpoints. Two checkpoints are taken when you execute both [memcached-kernel.sh](https://github.com/architecture-research-group/gem5-dpdk-setup/blob/main/run-scripts/memcached-kernel.sh) and [memcached-dpdk.sh](https://github.com/architecture-research-group/gem5-dpdk-setup/blob/main/run-scripts/memcached-dpdk.sh): one after booting Linux, and another after starting the memcached application.

_**`Taking checkpoints for memcachedKernel:`**_
![image](https://github.com/architecture-research-group/gem5-dpdk-setup/assets/103617993/09ea7d27-2bdc-405b-a06f-4793a55189ca)

```
./memcached-kernel.sh --take-checkpoint --num-nics 1 --script memcached_kernel.sh --l2-size 1MB --freq 3GHz
```
_**`Taking checkpoints for memcahedDPDK:`**_
![image](https://github.com/architecture-research-group/gem5-dpdk-setup/assets/103617993/55af3ffb-9403-47df-b61d-ff93302593b2)

```
./memached-dpdk.sh --take-checkpoint --num-nics 1 --script memcached_dpdk.sh --l2-size 1MB --freq 3GHz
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

