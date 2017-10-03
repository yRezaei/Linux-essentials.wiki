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
# Headless apllication requirments
```
sudo apt-get install gconf-service gconf-service-backend gconf2-common libasound2 libasound2-data libgconf-2-4 libnspr4 libnss3 libnss3-nssdb
```


