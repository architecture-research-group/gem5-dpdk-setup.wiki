[EtherLoadGen](https://github.com/architecture-research-group/gem5-dpdk-setup/blob/main/gem5/src/dev/net/load_generator_pcap.cc) is our hardware load generator model implemented as a SimObject in gem5. It operates in synthetic mode, where it constructs packet and trace mode, where it replays packet traces.

## In synthetic mode, three key steps are required:
### Build Ethernet frame
![image](https://github.com/architecture-research-group/gem5-dpdk-setup/assets/103617993/3347b011-4c2e-4a0d-b8e7-417db9ab2588)

###  Time Stamp Packet
![image](https://github.com/architecture-research-group/gem5-dpdk-setup/assets/103617993/7ff71ca8-d5d2-4303-96dc-48c041271419)

###  Send out the packet to the test node
![image](https://github.com/architecture-research-group/gem5-dpdk-setup/assets/103617993/289af95b-b40c-4b19-a48e-6e07e972cf6d)


## In trace mode, three key steps are required:
### Replay packet trace from a pcap file
![image](https://github.com/architecture-research-group/gem5-dpdk-setup/assets/103617993/c6edd08f-0548-4942-aa72-7bdb2521326c)
![image](https://github.com/architecture-research-group/gem5-dpdk-setup/assets/103617993/9f8d1a58-42fb-4d60-ac4b-a84147b7f723)
### Time Stamp Packet
![image](https://github.com/architecture-research-group/gem5-dpdk-setup/assets/103617993/6f6c4c4d-3c10-44e0-83ef-e96579eda4e3)
![image](https://github.com/architecture-research-group/gem5-dpdk-setup/assets/103617993/b868b88e-4833-466c-9f1d-9a8c03f901fb)
### Send out the packet to the test node
![image](https://github.com/architecture-research-group/gem5-dpdk-setup/assets/103617993/51c74b87-e4d2-4fea-8eb7-4cbd8df3400b)




