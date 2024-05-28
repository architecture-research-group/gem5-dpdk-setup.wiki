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