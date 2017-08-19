# Changing the appearance of username & path in bash
In order to modify the user name and directory path appearance in the bash, we need to modify the "~/.bashrc" file. The default appearance is "user@PC-name:path/to/some/directory &", to change it to "user path/to/some/directory >", we need to add the bellow settings.

echo 'export PS1="\[\033[38;5;190m\]\u\[$(tput sgr0)\]\[\033[38;5;15m\] \[$(tput sgr0)\]\[\033[38;5;45m\]\w\[$(tput sgr0)\]\[\033[38;5;15m\] \[$(tput sgr0)\]\[\033[38;5;190m\]>\[$(tput sgr0)\]\[\033[38;5;15m\] \[$(tput sgr0)\]"' >> ~/.bashrc && source ~/.bashrc

# Updating the system
sudo apt-get update && sudo apt-get upgrade -y && sudo apt-get dist-upgrade -y

# Installing necessary packages for developers
sudo apt-get install build-essential ubuntu-restricted-extras -y

sudo apt-get install vim git git-core git-gui cmake terminator -y


# Google chrome
wget -q -O - https://dl-ssl.google.com/linux/linux_signing_key.pub | sudo apt-key add - && sudo sh -c 'echo "deb http://dl.google.com/linux/chrome/deb/ stable main" >> /etc/apt/sources.list.d/googlechrome.list' && sudo apt-get update && sudo apt-get install google-chrome-stable

# Visual studio code
curl https://packages.microsoft.com/keys/microsoft.asc | gpg --dearmor > microsoft.gpg && sudo mv microsoft.gpg /etc/apt/trusted.gpg.d/microsoft.gpg && sudo sh -c 'echo "deb [arch=amd64] https://packages.microsoft.com/repos/vscode stable main" > /etc/apt/sources.list.d/vscode.list'

# NVIDIA driver
sudo add-apt-repository ppa:graphics-drivers/ppa && sudo apt update