[EtherLoadGen](https://github.com/architecture-research-group/gem5-dpdk-setup/blob/main/gem5/src/dev/net/load_generator_pcap.cc) is our hardware load generator model implemented as a SimObject in gem5. It operates in synthetic mode, where it constructs packet and trace mode, where it replays packet traces.

# In synthetic mode, three key steps are required:
Build Ethernet frame
![image](https://github.com/architecture-research-group/gem5-dpdk-setup/assets/103617993/3347b011-4c2e-4a0d-b8e7-417db9ab2588)

  Time Stamp Packet
![image](https://github.com/architecture-research-group/gem5-dpdk-setup/assets/103617993/f0046611-2951-4fa6-8f32-c3f1aa774383)
![image](https://github.com/architecture-research-group/gem5-dpdk-setup/assets/103617993/dbdc7e3c-4eab-4919-8843-78621ba2454b)

  Send out the packet to the test node
![image](https://github.com/architecture-research-group/gem5-dpdk-setup/assets/103617993/c4fab166-19b2-4065-b801-cad2a81760ad)
![image](https://github.com/architecture-research-group/gem5-dpdk-setup/assets/103617993/f5b8d064-88e8-4106-ba32-bea8b0829c28)
![image](https://github.com/architecture-research-group/gem5-dpdk-setup/assets/103617993/015f6b3f-9d2b-4840-a39f-fdf5bf44a458)

