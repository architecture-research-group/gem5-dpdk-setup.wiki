**Question: I get rte_config.h error when I try to build a disk image?**

![image](https://github.com/architecture-research-group/gem5-dpdk-setup/assets/103617993/33219888-5ed0-4802-a5be-a9ca29190814)

_**Answer**: In devcontainer, you should ensure $RTE_SDK is pointing to the dpdk-source directory. Secondly, you should use the following command:_
```
cd $GIT_ROOT/buildroot/package/dpdk/dpdk-source
export RTE_SDK=$(pwd)
meson setup build && cd build && ninja && ninja install
```
---
**Question: How can I add a new library or package to buildroot?**

Answer: To add a package such as memcached, pktgen, dpdk, etc to buildroot disk image, refer to [chapter 18](https://buildroot.org/downloads/manual/manual.pdf) of the buildroot manual. Some libraries (and packages eg memcached) are already available in buildroot. You can follow these steps to add a library (`such as libbsd`) to your diskimage:

##### Step 1:
Check if the library is already available in buildroot's package folder?
```
cd /buildroot
```
```
ls package/ | grep libbsd
```

---
**Question: How can I understand how to use the gem5 run-script for launching simulations?**

_**Answer:** Please take a look at [this](https://github.com/architecture-research-group/gem5-dpdk-setup/wiki/gem5-run-script) high-level description._

---

**Question: I get an error about "cannot find -lm5" when trying to build memcachedDPDK using buildroot for gem5 simulation?**

![image](https://github.com/architecture-research-group/gem5-dpdk-setup/assets/103617993/3abac015-6c61-4a51-92a7-49c58d4490d9)

**Answer:** m5 is the gem5 m5ops binary required to execute gem5 commands like `m5_checkpoint` or `m5_dump_stats` in an application (Refer to [memcached_client.cc](https://github.com/architecture-research-group/gem5-dpdk-setup/blob/main/applications/memcached_kernel/memcached_client.cc) to see how it is used). To resolve this, check that the path to gem5-lib are correct. In our case, it is used in CMakeLists.txt on line 102. 
 
![image](https://github.com/architecture-research-group/gem5-dpdk-setup/assets/103617993/a1ee0b04-fd5c-412b-865e-d18ac7cf7238)

---

**Question: What should I do when I get "undefined reference to xxx" while building memcachedDPDK?**
![image](https://github.com/architecture-research-group/gem5-dpdk-setup/assets/103617993/634aa8ae-bcda-44bb-8468-88cfea2e5818)

_**Answer:** On real-system, you can search for the required library and add it to the CMakeList.txt file similar to lbsd, lnuma, or lelf._

![image](https://github.com/architecture-research-group/gem5-dpdk-setup/assets/103617993/a29d2701-c79b-4272-a7c6-59a988c47c12)
![image](https://github.com/architecture-research-group/gem5-dpdk-setup/assets/103617993/5892e643-2d22-4266-b48c-0d9b88c1592a)

---

**Question: I encountered this libdpdk error not found when adding pktgen package to the buildroot diskimage?**

![image](https://github.com/architecture-research-group/gem5-dpdk-setup/assets/103617993/c3f884fd-ffff-4f06-96bd-f44062db73d9)

_**Answer:** Check that you have properly exported `RTE_SDK` to point to the `$GIT_ROOT/buildroot/package/dpdk/dpdk-source` (If you are using our devcontainer, this has been done). In some cases, you will also need to build dpdk by executing:_
```
cd $RTE_SDK
meson setup build && cd build && ninja && ninja install
```
---

**Question: How can I know that the buildroot disk image contains the application that I want to execute in gem5 Full System simulation?**

_**Answer:** Execute this command from `/buildroot` directory to check the output if the package is available. (This assumes you are using a devcontainer)_
```
ls output/target/usr/bin
```
![image](https://github.com/architecture-research-group/gem5-dpdk-setup/assets/103617993/6b1b9cdd-ff18-4a26-822c-6a2b535899f0)
