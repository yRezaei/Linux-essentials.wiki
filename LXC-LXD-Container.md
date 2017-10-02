# Installing the LXD
```
sudo groupadd --system lxd  && \
sudo usermod -G lxd -a <username>  && \
sudo apt-get install lxd lxd-client zfsutils-linux bridge-utils && \
sudo dpkg-reconfigure -p medium lxd  && \
sudo lxd init && \
lxc network show lxdbr0 && \
lxc network attach lxdbr0 my-container default eth0 && \
```

