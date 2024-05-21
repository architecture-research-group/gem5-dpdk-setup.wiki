## memcachedKernel on real system

### Step 1

Clone the gem5-dpdk-setup directory on drive node

```
git clone https://github.com/architecture-research-group/gem5-dpdk-setup
```
### Step 2 

Install the dependencies

```
apt-get install -y cmake libpcap-dev libgflags-dev
```

### Step 3

Build the memcached client

set _`USE_DPDK_NETWORKING`_ options to _`OFF`_ in [CMakeLists.txt](https://github.com/architecture-research-group/gem5-dpdk-setup/blob/main/applications/memcached_kernel/CMakeLists.txt)

![image](https://github.com/architecture-research-group/gem5-dpdk-setup/assets/103617993/e431f3a4-cbd3-4b68-b639-97963c778f0f)

```
cd applications/memcached-kernel/
```
```
mkdir build && cd build
```
```
cmake .. && make -j
```
_**`This will create the memcached_client binary in the build directory`**_

### Step 4

Set up memcached on another host system (**`server node`**)

```
sudo apt-get install -y memcached libmemcached-tools
```
### Step 5

Configure the client-server NIC interfaces

```
sudo ip address add <desired-IP-address>/<subnet-mask> dev <interface-name>
```
```
sudo ip link set <interface-name> up
```
### Step 6

Run memcached application and collect traces with tcpdump

_`On the client run (as an example):`_
```
./memcached_client --server_ip=<server-IP-address> --batching=16 --dataset_size=5000 --dataset_key_size="10-100-0.9" --dataset_val_size="10-100-0.5" --populate_workload_size=2000 --workload_config="10000-0.8-10000" --check_get_correctness=false
```

_`On the server run (as an example):`_
```
memcached -p 0 -U 11211
```
_`Open another session on the host machine running the server and run (as an example):`_
```
sudo tcpdump -i <interface-id eg. ens4f0> -s 65535 port 11211 -w <output-filename>.pcap
```

## memcachedDPDK on real system