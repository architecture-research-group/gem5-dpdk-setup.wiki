# Welcome to the gem5-dpdk-setup wiki!

<!-- ![image](https://github.com/architecture-research-group/gem5-dpdk-setup/assets/103617993/c6b60bba-9fc8-42cf-90a5-1ae039580798) -->
![image](https://github.com/architecture-research-group/gem5-dpdk-setup/assets/103617993/79517161-6f6e-47bf-87b4-562f977cb9ed)


## Userspace Networking in gem5

This documentation contains instructions, benchmarks, and files for running unmodified Intel&reg; Data Plane Development Kit (DPDK) in gem5 simulator.

There are three shortcomings in current architectural simulators with respect to evaluating future networked systesm:
1. _Existing simulations have outdated networking subsystem that can at best model a few tens of Gbps network throughput._
2. _Existing simulators use slow and sometimes inaccurate load generator applications running on different simulated nodes._
3. _There are limited standardized networking benchmark suite tailored for running in simulators with standardized metrics and evaluation methodology._

In this tutorial, we provide detailed steps on how to use a popular kernel-bypass framework Data Plane Development Kit [DPDK](https://www.dpdk.org/) in a state-of-the-art computer architecture simulator [gem5](https://www.gem5.org/).

## System Requirements
* gem5 is supported on Intel, ARM, AMD, Apple M1 architectures
* Test Node (DUT) running DPDK (real system ARM Neoverse N1 CPU)
* Drive Node running pktgen (real system Intel&reg; Sapphire Rapids)
* 100Gbps Mellanox Bluefield ConnectX-5 NIC (Test Node) or any [DPDK-enabled NIC](http://core.dpdk.org/supported/nics/)
* 100Gbps Mellanox Bluefield ConnectX-6 DX NIC (Drive Node) or any [DPDK-enabled NIC](http://core.dpdk.org/supported/nics/)
* If not using devcontainers
  * Install gem5 dependencies. Find [`here`](https://www.gem5.org/documentation/general_docs/building)
  * ```export GIT_ROOT=/path/to/gem5-dpdk-setup```

## Software Information
- gem5 v21.1.0.2  
- dpdk v20.11.03 ([gem5-dpdk](https://github.com/architecture-research-group/gem5-dpdk-setup/tree/main/buildroot/package/dpdk/dpdk-source))  
- dpdk v21.11.0 (ARM Neoverse N1)
- dpdk v23.03 (Intel&reg; Sapphire Rapids CPU)
- pktgen v23.03.0 (Intel&reg; Sapphire Rapids CPU)

## Getting Started
If you are new to gem5 or DPDK, you can visit the gem5 bootcamp [website](https://gem5bootcamp.github.io/gem5-bootcamp-env/modules/introduction/index/) or DPDK [documentation](http://doc.dpdk.org/guides/linux_gsg/) to learn more.

### Installing and setting up gem5
- clone the gem5 respository
```
git clone https://github.com/architecture-research-group/gem5-dpdk-setup
```
- download the arm bootloader `boot.arm64`, kernel image `vmlinux`, and disk image `rootfs.ext2` [here](https://kansas-my.sharepoint.com/personal/m258a886_home_ku_edu/_layouts/15/onedrive.aspx?FolderCTID=0x0120008DD494B3CBC36249B6C364FC7C206E2B&id=%2Fpersonal%2Fm258a886%5Fhome%5Fku%5Fedu%2FDocuments%2FAlian%20Research%20Group%2Fprojects%2F04%2Duserspace%2Dnetworking%2Din%2Dgem5%2Fresources%2Ddpdk).
- build `gem5.opt` and `gem5.fast`
```
cd gem5
scons build/<ISA>/gem5.fast -j $(nproc)
scons build/<ISA>/gem5.opt -j $(nproc)
```
### Installing DPDK
- Modified DPDK v20.11.3 `(with new benchmarks)` can be found in `/path/to/gem5-dpdk-setup/buildroot/package/dpdk/dpdk-source`
- DPDK v21.11 needed on ARM Neoverse N1
  ```
  cd dpdk-pktgen-build
  ``` 
- Modify the `DPDK_VER` environment variable in `dpdk_pktgen.sh` script (optional)
- source the DPDK installation script (_applies a patch that adds the changes we made to DPDK_)
  ```
  source dpdk_pktgen.sh
  ```
- build DPDK (on real system)
  ```
  install_dpdk
  ```
### Installing Pktgen
- Follow the steps above to install `dpdk` first before you install `pktgen`
- Modify `PKT_VER` environment variable in `dpdk_pktgen.sh` script (optional)
- source the pktgen installation script
  ```
  source dpdk_pktgen.sh
  ```
- download, install, and build pktgen
  ```
  install_pktgen
  ```

_We also developed a highly parameterizable load generator model that can run in gem5, sending requests at configurable rates to a server node running in the same simulation instance._



<!-- In this page, we will go through the steps to run a state-of-the-art userspace networking framework (DPDK) in gem5. We have also included information on how to run the same applications on real-system. We have made some extensions to both gem5 and DPDK to enable userspace networking in gem5 simulation. Please see our paper for more information. -->