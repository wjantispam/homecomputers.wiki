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
    
    ## Running this will fail in WSL2
    dean@DESKTOP-9P4ULB5:~
    $ sudo systemctl status mariadb
    System has not been booted with systemd as init system (PID 1). Can't operate.
    Failed to connect to bus: Host is down
   
    ## Use the following to start up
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



# Set up my profile


# Vim
## Motions
    H   M   L           -- High Middle Low
    zt  zz  zb          -- Put cursor position to top, middle, or bottom
    Ctrl+Y / Ctrl+E     -- Scrool Up and Down

## Editing
    :e[dit] [++opt] [+cmd] {file}
    :fin[d][!] [+opt] [+cmd] {file}
    gf
    Ctrl+^              -- Switch buffer

## Searching
    *                   -- search forward for word under cursor
    #                   -- Same as above, opposit direction
    gd                  -- go to local declaration
    :hls!               -- toggle search highlighting

## Bookmarks
    m{a-zA-Z}           -- set a bookmark
    `{mark}             -- acccess the bookmark
    :marks              -- shows all the current marks
    `.                  -- jump to last change

## Jumplist/Changelist
    Ctrl+O / Ctrl+I     -- Cycle through :jumps
    g; / g,             -- Cycle through :changes

## Buffers
    :bn                 -- go to next buffer
    :b {filename}       -- go to buffer {filename}
    :bd                 -- delete current buffer
    :buffers            -- print out all buffers
    :buffdo {cmd}       -- execute {cmd} for all buffers
    :n                  -- go to next file (based on args list)
    :arga {filename}    -- add {filename} to arg list
    :argl {files}       -- make a local arg copy via {files}
    :args               -- print out all arguments

## Windows (Buffer viewports)
    <Ctrl+w> s          -- split window
    <Ctrl+w> v          -- split vertically
    <Ctrl+w> q          -- close window
    <Ctrl+w> w          -- alternate window
    <Ctrl+w> r          -- rotate window
    :windo {cmd}        -- execute {cmd} for all windows
    :sf {FILE}          -- split window and :find {FILE}
    :vert {cmd}         -- make any split {cmd} be vertical

## Tabs (Window containers)
    gt                  -- go to next tab
    gT                  -- go to prev tab
    :tabc               -- close tab
    :tabe               -- open tab
    :tabo               -- close all other tabs



    :so %
    Reload this file -- useful to reload .vimrc file

    :ctrl+f
    Now you can use vim search etc to modify the cmd before you execute it

    :windo difft

    vim -O file1 file2

    Sample motions
    %                   go to first matching paren / bracket
    [count]+            down to first non-blank chra of line
    [count]$            to end of line
    [count]f/F{char}    to next occurance of {char} 
    [count]t/T{char}    to before next occurance of {char}
    [count]h/j/k/l
    [count]]m           Go to beginning of next method
    [count]w/W          go to a word/WORLD to the right
    [count]b/B          go to a word/WORLD to the left
    [count]e/E          go to a end of word/WORLD to the right 


## Examples
    [count][operations][text object/motion]
    6+                  6x go down to line start
    gUaW                capitalize a WORLD (gU --> Upcase)
    3ce                 3x change to word end
    4$                  4x go to end of line
    d]m                 delete to start of next method
    %                   jump to match of next paren or bracket


