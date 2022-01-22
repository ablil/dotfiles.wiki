# Java / Intellij IDEA
1. Install **Java**: `sudo dnf install java-11-openjdk-devel ant maven` or `sudo apt install default-jdk maven ant groovy`
2. Install apache **maven** & **ant**:  `sudo dnf install ant maven`
3. Install **Intellij Idea** from [official website](https://www.jetbrains.com/toolbox-app/)
4. Run **IntellijIdea/install.sh**
5. Install the following extensions on IntellijIdea: **GitToolBox**, **IdeaVim**, **Gruvbox Theme**, **KeyPromoter X**, **Lombok**
6. Install **groovy**: `sudo snap install groovy --classic`
7. Set Default version of java: `sudo update-alternative --config java`

# Python
1. Install **Python**: `sudo dnf install python3 python3-pip` or `sudo apt install python3 python3-pip`
2. Install some pacakges: `pip3 install requests howdoi setuptools wheel twine --user`

# Nodejs / Vscodehttps://code.visualstudio.com/
1. Install nodejs: `sudo dnf isntall nodejs npm` or `sudo apt install nodejs npm`
2. Install yarn: `sudo npm install -g yarn`
3. Follow instructions from [official website](https://code.visualstudio.com/) to install vscode
4. Run **Code/install.sh**

# Docker
1. Follow instructions from official [website]()
2. Enable docker at startup if necessary: `sudo systemctl enable docker && sudo systemctl start docker`
3. Add user to docker group: `sudo usermod -aG docker $USER`
4. Pull some images to save time later: `docker pull hello-world mysql postgres python redis alpine`

