# Installing the LXD container
1. Adding user to "lxd" user group
```
sudo groupadd --system lxd && \
sudo usermod -G lxd -a <username>
```

2. Installing the LXD
```
sudo apt-get install lxd lxd-client zfsutils-linux bridge-utils
```

3. Configuring the LXD
```
sudo dpkg-reconfigure -p medium lxd && \
sudo lxd init && \
lxc network create lxdbr0 && \
lxc network attach lxdbr0 my-container default eth0
```
# Creating the container
```
lxc launch ubuntu:16.04 <container-name> && \
lxc exec <container-name> -- sudo --login --user ubuntu
```


# Headless apllication requirments
```
sudo apt update && sudo apt upgrade -y && \
sudo apt-get install gconf-service gconf-service-backend gconf2-common libasound2 libasound2-data libgconf-2-4 libnspr4 libnss3 libnss3-nssdb fonts-liberation xdg-utils libxss1 libappindicator1 libindicator7 && \
sudo apt -y install vim git unzip && \
wget https://dl.google.com/linux/direct/google-chrome-stable_current_amd64.deb && \
sudo dpkg -i google-chrome*.deb && \
sudo apt-get update && \
rm -rf google-chrome*.deb && \
wget https://chromedriver.storage.googleapis.com/2.22/chromedriver_linux64.zip && \
unzip chromedriver_linux64.zip && \
sudo cp ./chromedriver /usr/bin/ && \
sudo chmod ugo+rx /usr/bin/chromedriver && \
rm -rf chromedriver_linux64.zip && \
rm -rf chromedriver && \
sudo apt-get -y install libxpm4 libxrender1 libgtk2.0-0 libnss3 libgconf-2-4 && \
sudo apt-get -y install xvfb gtk2-engines-pixbuf && \
sudo apt-get -y install xfonts-cyrillic xfonts-100dpi xfonts-75dpi xfonts-base xfonts-scalable && \
sudo apt-get -y install imagemagick x11-apps
```

# Running the X Virtual Framebuffer
```
Xvfb -ac :99 -screen 0 1600x900x24 &
export DISPLAY=:99
```

# Testing
1. Inside container
```
xwd -root -display :99 | convert xwd:- screenshot.png
```
2. Inside host
```
lxc file pull <container-name>/home/ubuntu/screenshot.png . && \
display screenshot.png
```

# IP rules for container
```
1. Adding
   sudo iptables -t nat -A PREROUTING -p tcp -i enp2s0 --dport 44441 -j DNAT --to-destination 10.183.238.213:44441
2. Removing
   sudo iptables -t nat -D PREROUTING -p tcp -i enp2s0 --dport 44442 -j DNAT --to-destination 10.183.238.213:44442
```
