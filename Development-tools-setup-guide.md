# Development tools setup guide
Quick setup guide to help you get all the development tools we use

# VS Code

VS Code is our most common code editor

[Download here](https://code.visualstudio.com/)

## PlatformIO

PlatformIO is a extension to VS code that allows you to code for arduino microcontrollers directly while using all the power of VS Code

[Install guide](https://randomnerdtutorials.com/vs-code-platformio-ide-esp32-esp8266-arduino/)

# Arduino

Arduino IDE contains all the necessary components to begin writing code to multipe microcontroller boards

[Download here](https://www.arduino.cc/en/software) (I would recommend downloading the old version for now if you are a beginner)

# ESP-32 Drivers and necessary components

ESP-32 is our microprocessor of choice. Getting it to work with you computer might require some additional tinkering compared to most arduino boards

[First check if you need the USB-UART Drivers](https://bromleysat.com/installing-drivers-for-the-esp32/)

[Install guide](https://docs.espressif.com/projects/arduino-esp32/en/latest/installing.html)

[Alternative install guide](https://microcontrollerslab.com/install-esp32-arduino-ide/)

# Autodesk Eagle

Eagle is our PCB design software of choice. Don't worry if it looks intimidating at first. It is easier than it looks, just ask the co-leads or a more experience colleague if you have questions.

Get the student license for Fusion 360 here: [Autodesk Free Student Software](https://www.autodesk.com/education/edu-software/overview?sorting=featured&filters=individual)

[Download EAGLE here](https://www.autodesk.com/products/eagle/free-download) and then log in with your autodesk account holding the license

# Solidworks
Solidworks is our preffered CAD (Computer Aided Design) software and is really useful and designing anything physical and can even do cool simulations.

If you know how to get free Solidworks without resorting to cracks from the deep web edit this section to teach how. In any way, the computer on the computer lab of the second floor of the engineering terrace have solidworks on them.

# Github
Github (this website) is mostly an online system/server for version management of repositories, which means it keeps track of our code for us and makes it easier to build our codebase bit by bit. Git is the version management software itself. Git connects to Github where the code is posted to. It is recommended that if you work with code you install git in your system.

[Install Git](https://github.com/git-guides/install-git)

If you want to upload and download code very easily on the command line, I would highly recommend you add a ssh key to your github account. With the ssh key you create a secure signature from your computer to the Github server that allows you to do everything using the command line.

[SSH Key guide](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/about-ssh) (Check all the sections, up to "working with ssh key passphrases")

# Windows Subsystem Linux
If you have a windows machine and work with software, this is probably the best install you will ever make in your life. Windows Subsystem Linux (WSL) is an amazing tool that essentially runs a linux distro, including kernel and everything in parallel with your windows system. They even share access to each other's file system. WSL allows you to develop software in a linux enviroment, which makes it infinitely many times simples and better than doing so in windows.

[Install WSL](https://docs.microsoft.com/en-us/windows/wsl/install)

Our recommended distro is Ubuntu: [Download Ubuntu for Windows](https://apps.microsoft.com/store/detail/ubuntu/9PDXGNCFSCZV?hl=en-us&gl=us)

It can not understate how better your development experience will be with WSL so it highly recommend for those with Windows computers. It is also important to note that our development is Unix focused so that will help a lot with our codebase as well, even if you don't end up using it outside of CSI.

# Python
Python is a super cool and easy to use programming language and we use it a lot in Electronics and CSI in general.

It is highly recommended that you install the lastest Python 3.x.x version with a 64-bit install. If you use WSL I usually recommend you install it in both Windows and Linux.

[Install Python Guide](https://wiki.python.org/moin/BeginnersGuide/Download)

## Recommended Python Packages
Install those in the requirements.txt file of each repo by using:

`pip install -r requirements.txt`

Other than that we recommend the following:

### [PySerial](https://pythonhosted.org/pyserial/)

### [Pandas](https://pandas.pydata.org/)

### [Jupyter Notebook](https://jupyter.org/)

### [NumPy](https://numpy.org/)

### [Flask](https://flask.palletsprojects.com/en/2.2.x/)


