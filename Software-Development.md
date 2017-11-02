# Packages and tools for configuration
```
sudo apt install cmake libtool pkg-config autoconf automake -y
```

# IDE
1. VIM
```
sudo apt-get install vim
```

2. Visual Studio Code
```
curl https://packages.microsoft.com/keys/microsoft.asc | gpg --dearmor > microsoft.gpg && \
sudo mv microsoft.gpg /etc/apt/trusted.gpg.d/microsoft.gpg && \
sudo sh -c 'echo "deb [arch=amd64] https://packages.microsoft.com/repos/vscode stable main" > /etc/apt/sources.list.d/vscode.list' && \
sudo apt-get update && \
sudo apt-get install code
```

# Programming language
1. Latest gcc - g++
```
sudo apt-get software-properties-common -y && \
sudo add-apt-repository ppa:ubuntu-toolchain-r/test -y && \
sudo apt-get update -y && \
sudo apt-get install gcc-7 g++-7 -y && \
sudo update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-7 60 --slave /usr/bin/g++ g++ /usr/bin/g++-7 && \
sudo update-alternatives --config gcc
```

2. Python 3.x
```
cd ~/Downloads && \
wget https://repo.continuum.io/archive/Anaconda3-4.4.0-Linux-x86_64.sh && \
bash Anaconda3-4.4.0-Linux-x86_64.sh && \
rm Anaconda3-4.4.0-Linux-x86_64.sh  && \
source ~/.bashrc && \
conda update conda
```

# GUI, OpenGL, ...
1. Few OpenGl related packages
```
sudo apt-get install mesa-utils libxmu-dev libxi-dev libgl-dev libosmesa-dev -y
```
2. Glew - The OpenGL Extension Wrangler Library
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

3. GLM - OpenGL Mathematics
```
cd ~/Downloads && \
git clone https://github.com/g-truc/glm.git glm && \
cd glm && \
cmake . && \
make && \
sudo make install && \
cd && rm -rf ~/Downloads/glm
```

4. SDL - Simple DirectMedia Layer
```
cd ~/Downloads && \
git clone https://github.com/SDL-mirror/SDL.git sdl && \
cd sdl && \
./configure && \
make && \
sudo make install && \
cd && rm -rf ~/Downloads/sdl
```
# Networking - ZMQ
```
cd ~/Downloads && \
git clone https://github.com/zeromq/libzmq.git libzmq  && \
cd libzmq && ./autogen.sh && ./configure && make && sudo make install && sudo ldconfig && \
cd .. && rm -rf libzmq  && \
git clone https://github.com/zeromq/cppzmq.git cppzmq && \
cd cppzmq && mkdir build && cd build && cmake .. && sudo make -j4 install && \
cd && rm -rf ~/Downloads/cppzmq
```

# Eigen - C++ template library for linear algebra
```
cd ~/Downloads && \
hg clone https://bitbucket.org/eigen/eigen/ && \
cd eigen && mkdir build && cd build && cmake .. && \
sudo make install && \
cd && rm -rf ~/Downloads/eigen
```