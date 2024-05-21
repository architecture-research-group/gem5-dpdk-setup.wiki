### Step 1

Clone the application source code

```
git clone https://github.com/jumeike/CAL-DPDK-GEM5 -b pcap
```

### Step 2 

Open the directory in a vscode devcontainer and install the dependencies
_`(ensure that the ubuntu version matches with that of the real system where you want to run the application else you'd get GLIBC compatibility errors)`_

```
apt-get -y update && apt-get -y upgrade && apt-get install -y cmake meson ninja-build libibverbs-dev libevent-dev rdma-core libgflags-dev libpcap-dev
```

### Step 3

Set up the environment for building the DPDK-based KVS client and server binaries

#### Download & extract DPDK source code
```
wget https://fast.dpdk.org/rel/dpdk-20.11.3.tar.gz
```
```
tar -xzf dpdk-20.11.3.tar.gz
```
#### Build DPDK
```
cd dpdk-stable-20.11.3
```
```
meson setup build
```
```
cd build && ninja && ninja install
```
```
cd .. && export RTE_SDK=$(pwd)
```

### Step 4

Build the memcached client and server

set _`USE_DPDK_NETWORKING`_ options to _`ON`_ in _`CMakeLists.txt`_
```
cd $GIT_ROOT/applications/memcached_kernel
```
```
mkdir build && cd build
```
```
cmake .. && make -j
```
This builds `memcached_client`, `dpdk_pcap` in the current `build` directory and `memcached` server in `$GIT_ROOT/applications/memcached_kernel/memcached` directory


### Step 5

Configure the client-server NIC interfaces

_`Make sure to set all interfaces on the NIC card else an error occurs during runtime`_
```
sudo ip address add <desired-IP-address>/<subnet-mask> dev <interface-name>
```
```
sudo ip link set <interface-name> up
```

### Step 6

Run DPDK-based Memcached application and collect traces with dpdk_pcap

_`On the client run (as an example):`_
```
./memcached_client --server_mac=<server-MAC-addr> --batching=16 --dataset_size=5000 --dataset_key_size="10-100-0.9" --dataset_val_size="10-100-0.5" --populate_workload_size=2000 --workload_config="10000-0.8" --check_get_correctness=false
```

_`On the server run (as an example):`_
```
sudo ../memcached/memcached -u root
```
_`Open another session on the host machine running the server and run (as an example):`_
```
sudo ./dpdk_pcap -- --pdump 'port=0,queue=*,tx-dev=<tx-output-filename>.pcap,rx-dev=<rx-output-filename>.pcap
```
