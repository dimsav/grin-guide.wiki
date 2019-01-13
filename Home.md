This is a guide for a fresh installation of ubuntu 16.04.

1. [Install all the requirements](#1-install-all-the-requirements)
2. [Install the node](#2-install-the-node)
3. [Install the miner](#3-install-the-miner)
4. [Links](#links)

## 1. Install all the requirements

```
apt-get update
```

### Install the cude (gpu) drivers

[Instructions](https://github.com/dimsav/grin-guide/wiki/Install-nvidia-driver-(cuda))

### Install cmake

```
cd ~
apt-get update
apt-get install -y build-essential
apt-get install -y git
wget https://cmake.org/files/v3.10/cmake-3.10.1.tar.gz
tar -xzvf cmake-3.10.1.tar.gz
cd cmake-3.10.1
./bootstrap
make
make install
cd ..
rm cmake-3.10.1.tar.gz
rm -rf cmake-3.10.1
```

### Install clang

```
apt-get update
apt-get install -y clang-3.8
```

### Install rust

```
curl https://sh.rustup.rs -sSf | sh
```

### Package dependencies

```
apt-get install -y openssl pkg-config libssl-dev libncurses5-dev libncursesw5-dev
```

## 2. Install the node

### Create the code directory

```
cd ~
mkdir code
```

To use a specific version (tag), see the list [here](https://github.com/mimblewimble/grin/releases).

```
cd ~/code
git clone https://github.com/mimblewimble/grin.git
cd grin
git checkout tags/0.5.1 -b 0.5.1
cargo build --release
```

The executable will be saved at the path /root/grin/target/release/grin

### Create the node project and config

```
cd ~
mkdir node-1
cd node-1
~/grin/target/release/grin --floonet server config
```

### Add to path

```
echo 'export PATH="/root/code/grin/target/release:$PATH"' >> ~/.bashrc
```

### Edit the node (server) config

```
run_tui = false
enable_stratum_server = true
```

### Setup a wallet 

```
cd ~/node-1
grin --floonet wallet init
```

### Run the wallet listener in the background

```
cd ~/node-1
nohup grin --floonet wallet -p my_password listen &
```

### Run the node in the background

```
cd ~/node-1
nohup grin --floonet &
```

## 3. Install the miner

```
cd ~/code
git clone https://github.com/mimblewimble/grin-miner.git
cd grin-miner
git submodule update --init
git checkout tags/0.5.1 -b 0.5.1
cargo build --release
```

### Add to path

```
echo 'export PATH="/root/code/grin-miner/target/release:$PATH"' >> ~/.bashrc
```

### Make the miner directory and config

```
cd ~
mkdir miner-1
cd ~/code/grin-miner
cp grin-miner.toml  ~/miner-1
```

### Update the config

```
cd ~/miner-1
vim grin-miner.toml
```

```
run_tui = false
stratum_server_addr = "127.0.0.1:13416" # make sure the port is right
```


### Run the miner in the background

```
cd ~/miner-1
nohup grin-miner &
```

## Links

- [Official docs](https://github.com/mimblewimble/docs/wiki)
- https://www.grin-forum.org/t/how-to-mine-cuckoo-30-in-grin-help-us-test-and-collect-stats/152
- https://github.com/mimblewimble/docs/wiki/How-to-use-grin
- (old but helpful) https://howtomine.co/2018/01/11/how-to-mine-grin-testnet/
- [Learn rust tutorial](https://zsiciarz.github.io/24daysofrust/)
