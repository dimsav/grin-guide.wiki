This is a guide for a fresh installation of ubuntu 16.04.

1. [Install all the requirements](#1-install-all-the-requirements)
2. [Install the node](#2-install-the-node)
3. [Install the miner](#3-install-the-miner)
4. [Links](#links)

## 1. Install all the requirements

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

### Create the grin directory

```
cd ~
mkdir grin
```

### Download the binary

```
wget https://github.com/mimblewimble/grin/releases/download/v0.5.2/grin-v0.5.2-478131988-linux-amd64.tgz
tar zxvf grin-v0.5.2-478131988-linux-amd64.tgz
rm grin-v0.5.2-478131988-linux-amd64.tgz
```

### Add to path and restart the terminal

```
echo 'export PATH="/root/grin:$PATH"' >> ~/.bashrc
exit
```

### Create the node (server) config

```
cd ~/grin
grin --floonet
```

### Update the node (server) config

```
vim ~/.grin/floo/grin-server.toml
```

Do these changes

```
run_tui = false
enable_stratum_server = true
```

### Setup a wallet 

```
cd ~/node-1
grin --floonet wallet init
```

### Initialize a wallet

```
cd ~/grin
grin --floonet wallet init
```

### Run the wallet listener in the background

```
cd ~/grin
nohup grin --floonet wallet -p my_password listen &
```

### Run the node in the background

```
cd ~/node-1
nohup grin --floonet &
```

## 3. Install the miner

```
cd ~/grin
wget https://github.com/mimblewimble/grin-miner/releases/download/v0.5.2/grin-miner-v0.5.2-478277646-osx.tgz
tar zxvf grin-miner-v0.5.2-478277646-osx.tgz
```

### Update the config

```
vim ~/grin/grin-miner.toml
```

```
run_tui = false
stratum_server_addr = "127.0.0.1:13416" # make sure the port is right
```

### Run the miner in the background

```
cd ~/grin
nohup grin-miner &
```

## Links

- [Official docs](https://github.com/mimblewimble/docs/wiki)
- https://www.grin-forum.org/t/how-to-mine-cuckoo-30-in-grin-help-us-test-and-collect-stats/152
- https://github.com/mimblewimble/docs/wiki/How-to-use-grin
- (old but helpful) https://howtomine.co/2018/01/11/how-to-mine-grin-testnet/
- [Learn rust tutorial](https://zsiciarz.github.io/24daysofrust/)
