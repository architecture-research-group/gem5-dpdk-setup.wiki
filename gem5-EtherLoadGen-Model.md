EtherLoadGen is our hardware load generator model implemented as a SimObject in gem5. It operates in synthetic mode, where it constructs packet and trace mode, where it replays packet traces.

## In [synthetic mode](https://github.com/architecture-research-group/gem5-dpdk-setup/blob/main/gem5/src/dev/net/load_generator.cc), three key steps are required:
### 1. Build Ethernet frame
![image](https://github.com/architecture-research-group/gem5-dpdk-setup/assets/103617993/ba5828eb-9bbe-4c71-a115-e37d0c23ec16)

###  2. Time Stamp Packet
![image](https://github.com/architecture-research-group/gem5-dpdk-setup/assets/103617993/636e7bca-7819-41f7-b4d2-a5e2717a6c06)

###  3. Send out the packet to the test node
![image](https://github.com/architecture-research-group/gem5-dpdk-setup/assets/103617993/3a536d29-cbc4-4f27-937f-7ff3b358af19)


## In [trace mode](https://github.com/architecture-research-group/gem5-dpdk-setup/blob/main/gem5/src/dev/net/load_generator_pcap.cc), three key steps are required:
### 1. Replay packet trace from a pcap file
![image](https://github.com/architecture-research-group/gem5-dpdk-setup/assets/103617993/c6edd08f-0548-4942-aa72-7bdb2521326c)
![image](https://github.com/architecture-research-group/gem5-dpdk-setup/assets/103617993/9f8d1a58-42fb-4d60-ac4b-a84147b7f723)
### 2. Time Stamp Packet
![image](https://github.com/architecture-research-group/gem5-dpdk-setup/assets/103617993/6f6c4c4d-3c10-44e0-83ef-e96579eda4e3)
![image](https://github.com/architecture-research-group/gem5-dpdk-setup/assets/103617993/b868b88e-4833-466c-9f1d-9a8c03f901fb)
### 3. Send out the packet to the test node
![image](https://github.com/architecture-research-group/gem5-dpdk-setup/assets/103617993/51c74b87-e4d2-4fea-8eb7-4cbd8df3400b)




