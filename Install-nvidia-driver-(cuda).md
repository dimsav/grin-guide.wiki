## Download and run the installer

To get the latest version, visit the [download page](https://developer.nvidia.com/cuda-downloads?target_os=Linux&target_arch=x86_64&target_distro=Ubuntu&target_version=1604&target_type=debnetwork) and select the deb(network) option. Then right click the download button and copy the url of the deb file.

```
apt-get update
wget https://developer.download.nvidia.com/compute/cuda/repos/ubuntu1604/x86_64/cuda-repo-ubuntu1604_10.0.130-1_amd64.deb
dpkg -i cuda-repo-ubuntu1604_10.0.130-1_amd64.deb
apt-key adv --fetch-keys https://developer.download.nvidia.com/compute/cuda/repos/ubuntu1604/x86_64/7fa2af80.pub
apt-get update
apt-get install cuda
```

### Add dir to path

```
echo 'export PATH="/usr/local/cuda/bin:$PATH"' >> ~/.bashrc
```

### Reboot

```
reboot
```

### Make sure it worked

```
nvcc --version
```

We should the version