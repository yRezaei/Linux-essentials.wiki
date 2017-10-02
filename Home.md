# Linux (Ubuntu) Essentials
## Preparing the system by installing all updates
```
sudo apt-get update -y && \
sudo apt-get upgrade -y && \
sudo apt-get dist-upgrade -y && \
sudo apt-get install build-essential ubuntu-restricted-extras -y
```

## Few useful software
```
sudo apt-get install wget curl git git-core vim terminator -y
```

## OpenGL related packages
```
sudo apt-get install mesa-utils libxmu-dev libxi-dev libgl-dev libosmesa-dev -y
```

## Customizing the bash appearance
```
echo 'export PS1="\[\e[38;5;184m\]\u\[\e[38;5;44m\]@\[\e[38;5;184m\]\h \[\e[38;5;44m\]\w \[\e[38;5;255m\]>\[\e[00m\] "' >> ~/.bashrc && \
source ~/.bashrc
```
## Google chrome stable
```
wget -q -O - https://dl-ssl.google.com/linux/linux_signing_key.pub | sudo apt-key add - && \
sudo sh -c 'echo "deb [arch=amd64] http://dl.google.com/linux/chrome/deb/ stable main" >> /etc/apt/sources.list.d/googlechrome.list' && \
sudo apt-get update && \
sudo apt-get install google-chrome-stable
```

## Visual studio code
```
curl https://packages.microsoft.com/keys/microsoft.asc | gpg --dearmor > microsoft.gpg && \
sudo mv microsoft.gpg /etc/apt/trusted.gpg.d/microsoft.gpg && \
sudo sh -c 'echo "deb [arch=amd64] https://packages.microsoft.com/repos/vscode stable main" > /etc/apt/sources.list.d/vscode.list' && \
sudo apt-get update && \
sudo apt-get install code
```

## Installing latest gcc/g++
```
sudo apt-get software-properties-common -y && \
sudo add-apt-repository ppa:ubuntu-toolchain-r/test -y && \
sudo apt-get update -y && \
sudo apt-get install gcc-7 g++-7 -y && \
sudo update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-7 60 --slave /usr/bin/g++ g++ /usr/bin/g++-7 && \
sudo update-alternatives --config gcc
```

## Glew - The OpenGL Extension Wrangler Library
```
cd ~/Downloads && \
git clone https://github.com/nigels-com/glew.git glew && \
cd glew && \
make extensions && \
make && \
sudo make install && \
sudo ln -s /usr/lib64/libGLEW.so.2.1 /usr/local/lib/libGLEW.so.2.1 && \
cd && rm -rf ~/Downloads/glew
```

## GLM - OpenGL Mathematics
```
cd ~/Downloads && \
git clone https://github.com/g-truc/glm.git glm && \
cd glm && \
cmake . && \
make && \
sudo make install && \
cd && rm -rf ~/Downloads/glm
```

## SDL - Simple DirectMedia Layer
```
cd ~/Downloads && \
git clone https://github.com/SDL-mirror/SDL.git sdl && \
cd sdl && \
./configure && \
make && \
sudo make install && \
cd && rm -rf ~/Downloads/sdl
```

## Java
```
sudo add-apt-repository ppa:webupd8team/java && \
sudo apt-get update && \
sudo apt-get install oracle-java8-installer
```