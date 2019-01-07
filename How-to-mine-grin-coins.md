This is a guide for a fresh installation of ubuntu 16.04.

1. [Install all the requirements](#Install all the requirements)
2. Install the node
3. Install the miner

## Install all the requirements

### Install cmake

```
cd ~
apt-get update
apt-get install build-essential
apt-get install git
wget https://cmake.org/files/v3.10/cmake-3.10.1.tar.gz
tar -xzvf cmake-3.10.1.tar.gz
cd cmake-3.10.1
./bootstrap
make
make install
```

### Install clang

```
apt-get update
apt-get install clang-3.8
```

### Install rust

```
curl https://sh.rustup.rs -sSf | sh
rustc -V
```

# Install the node

# Install the miner