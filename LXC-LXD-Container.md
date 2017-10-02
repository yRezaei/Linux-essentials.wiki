# Installing the LXD
```
sudo apt-get install lxd lxd-client zfsutils-linux bridge-utils && \
sudo lxd init && \
lxc network show lxdbr0 && \
lxc network attach lxdbr0 my-container default eth0 && \
```

