Windows
WSL has its own file system so it best to avoid using windows file system within WSL
### Debian 11

    sudo apt-get update && sudo apt-get upgrade
    sudo apt install wget
    sudo apt-get -y install xz-utils # requires to unpack xz files
    sudo apt-get -y install bsdmainutils # install `cal` cmd

#### Optional Tools
    apt-get install exa # exa is a modern replacement for ls. https://github.com/ogham/exa
    apt-get install mdp # mdp - A command-line based markdown presentation tool https://github.com/visit1985/mdp
    apt-get install bat # A cat(1) clone with syntax highlighting and Git integration https://github.com/sharkdp/bat
    apt-get install ripgrep # ripgrep recursively searches directories for a regex pattern while respecting your gitignore https://github.com/BurntSushi/ripgrep
    
#### Running MariadDB
Installation is described in https://www.howtoforge.com/how-to-install-mariadb-on-debian-11/
Note the following fix for WSL
    dean@DESKTOP-9P4ULB5:~
    $ sudo systemctl status mariadb
    System has not been booted with systemd as init system (PID 1). Can't operate.
    Failed to connect to bus: Host is down

    dean@DESKTOP-9P4ULB5:~
    $ sudo service mariadb start
    Starting MariaDB database server: mariadbd.

#### Install Python 3.8
https://www.linuxcapable.com/how-to-install-python-3-8-on-debian-11-bullseye/
    wget https://www.python.org/ftp/python/3.8.12/Python-3.8.12.tar.xz
    tar -xf Python-3.8.12.tar.xz
    # Now install the dependencies required to install Python 3.8:
    sudo apt install build-essential zlib1g-dev libncurses5-dev libgdbm-dev libnss3-dev libssl-dev libsqlite3-dev libreadline-dev libffi-dev curl libbz2-dev -y
    cd ./Python3.8.12/ && ./configure --enable-optimizations --enable-shared
    make -j 4 # -j is for the number of CPUs
    # It’s advised to use the make altinstall command NOT to overwrite the default Python 3 binary system.
    sudo make altinstall
    sudo ldconfig ~/Python3.8.12

#### Install PIP
    wget https://bootstrap.pypa.io/get-pip.py
    python3.8 get-pip.py
    python3.8 -m pip install --upgrade pip

#### Example of new Python project
    mkdir test_app && cd test_app
    python3.8 -m venv test_app_venv
    source test_app_venv/bin/activate


