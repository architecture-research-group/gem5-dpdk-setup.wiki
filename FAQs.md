**Q: I get rte_config.h error when I try to build a disk image?**

![image](https://github.com/architecture-research-group/gem5-dpdk-setup/assets/103617993/33219888-5ed0-4802-a5be-a9ca29190814)

A: In devcontainer, you should ensure $RTE_SDK is pointing to the dpdk-source directory. Secondly, you should use the following command:
```
cd $GIT_ROOT/buildroot/package/dpdk/dpdk-source
export RTE_SDK=$(pwd)
meson setup build && cd build && ninja && ninja install
```


**Q: How can I use the gem5 run-script?**

A: You should take a look at [this](https://github.com/architecture-research-group/gem5-dpdk-setup/wiki/gem5-run-script) description.