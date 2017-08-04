## Installation

### Linux
1. Download and run installation script:
`wget https://raw.githubusercontent.com/golemfactory/golem/develop/Installer/Installer_Linux/install.sh`
2. Make sure that script can be executed
`chmod +x install.sh`
3. Launch script
`./install.sh`
4. You might be asked for root password
5. If any dependencies needs to be installed, you will be asked if you want to install them. We strongly recommend to agree.
6. When the script terminates, the program, along with dependencies, will be installed. All you need to do is to restart your PC.

### Windows
1. Download latest installer from [[this site|https://github.com/golemfactory/golem/releases]]
2. Launch installer
3. Accept License Agreement

[[https://golem.network/img/screens/1.png|alt=1.png]]

4. Select location

[[https://golem.network/img/screens/2.png|alt=2.png]]

5. You can create a desktop shortcut

[[https://golem.network/img/screens/3.png|alt=3.png]]

6. Click `Install`
7. Accept License Agreement for Microsoft Visual C++2013 and click `Install`

[[https://golem.network/img/screens/4.png|alt=4.png]]

8. Next Docker Toolbox will be installed. You need to allow to install additional device software

[[https://golem.network/img/screens/5.png|alt=5.png]]

9. Accept Geth's License Agreement

[[https://golem.network/img/screens/6.png|alt=6.png]]

10. Click Next (you can also install Development tools, but it isn’t required)

[[https://golem.network/img/screens/7.png|alt=7.png]]

11. Select Destination Folder for Geth, click Install and, when finished, click Close

[[https://golem.network/img/screens/8.png|alt=8.png]]

12. Golem with all dependencies has been installed, click finish


### macOS
Type in terminal
1. `brew tap caskroom/cask`
2. `brew tap golemfactory/golem`
3. `brew cask install golem`

For more details and troubleshooting, please visit the official [[github repository|https://github.com/golemfactory/homebrew-golem]].

## Post Setup

If you dont have a public ip, you need to forward ports 40102,40103 and 3282 to your machine from your router for golem to accept tasks.
Refer 
https://bitcoin.org/en/full-node#enabling-connections for port forwarding instructions but use above ports instead.
You may also need to open the ports through your firewall.

## Graphical interface

   - **Windows**

      You can launch golem golem from shortcut on your desktop or search it in the _Start_ menu

      [[https://golem.network/img/screens/Untitled.png|alt=gui]]

   - **Linux**

      Launch `golem` command

   - **macOS**

      Type `golem` into Spotlight or select `golem` from _Applications_.

For more info see [[this instruction|https://docs.golem.network]]

## Command line interface

   - **On Windows**

      Open the windows command prompt and type: 

      `golemapp --nogui`

      And wait for Golem to start. Then type (in another console window):

      `golemcli -i`

      to use the command line interface in interactive mode.

   - **On Linux/macOS**

      In terminal write:

      `golemapp --nogui`

      And wait for Golem to start. Then type (in another terminal):

      `golemcli -i`

      to use the command line interface in interactive mode.


# Running from the source

## Getting the code

Clone the repo

```
git clone https://github.com/golemfactory/golem.git
```

## System setup

### Ubuntu

**Dependencies**

1. Install additional libraries: 
  - `sudo apt-get install openssl python3-dev python3-pyqt5 qt5-default pyqt5-dev-tools libffi-dev pkg-config libjpeg-dev libopenexr-dev libssl-dev autoconf libgmp-dev libtool python3-netifaces python3-psutil build-essential python3-pip`
  - `pip install -r requirements.txt`

4. To run tests install additional libraries:
  - `sudo apt-get install libyaml-dev pytest mock`

If you run into import problems, e.g. `ImportError: cannot import name keccak`, run:
  - `sudo apt-get remove python-crypto`
  - `sudo pip install --upgrade pycryptodome`

**Build taskcollector**

1. Install FreeImage (version 3.17.0 or newer):
  - from source:
    - download source code from [[this site|http://golem.network/FreeImage.zip]]
    - `unzip <free_image_archive>`
    - `cd FreeImage`
    - `make`
    - `sudo make install`
    - `make clean`
2. Build taskcollector:
  - `cd apps/rendering/resources/taskcollector`
  - `make`

### Ubuntu: Alternative method using virtualenv

Steps 1 and 2 below are covered in [[more detail here|http://docs.python-guide.org/en/latest/dev/virtualenvs/]]

1. Install `virtualenv` and `virtualenvwrapper`:

   ```
   $ pip install virtualenv virtualenvwrapper
   $ source /usr/local/bin/virtualenvwrapper.sh
   ```
   The script `virtualenvwrapper.sh` provides additional commands that we'll use below.

2. Create a virtual env:

   ```
   $ mkvirtualenv golem-env
   ```
   This creates `~/.virtualenvs/golem-env`.
   At this point `(golem-env)` should appear at the beginning of your prompt. Cool!

3. Install dependencies in the virtual env using `pip`

   ```
   (golem-env)$ pip install -r requirements.txt
   ```
   The following versions got installed on my system (ubuntu 16.04):
   ```
   Successfully installed OpenEXR-1.2.0 Pillow-3.0.0 PyOpenSSL-16.1.0 PyYAML-3.12 Twisted-16.4.0 appdirs-1.4.0 autobahn-0.16.0 base58-0.2.3 bitcoin-1.1.42 cbor2-3.0.1 certifi-2016.8.31 cffi-1.8.2 click-6.6 coverage-4.2 cryptography-1.5 devp2p-0.8.0 dill-0.2.5 docker-py-1.7.2 enum34-1.1.6 ethereum-1.5.2 ethereum-client-utils-0.3.2 ethereum-rpc-client-0.4.4 gevent-1.1.2 greenlet-0.4.10 idna-2.1 ipaddress-1.0.16 jsonpickle-0.9.3 multihash-0.1.1 ndg-httpsclient-0.4.2 netifaces-0.10.4 ovh-0.4.5 pbkdf2-1.3 peewee-2.8.3 pluggy-0.3.1 psutil-4.3.1 py-1.4.31 pyasn1-0.1.9 pycparser-2.14 pycryptodome-3.4 pyelliptic-1.5.7 pyethash-0.1.27 pysha3-0.3 pystun-0.1.0 pyvbox-1.0.0 qt4reactor-1.6 repoze.lru-0.6 requests-2.8.1 rlp-0.4.6 scrypt-0.7.1 secp256k1-0.12.1 six-1.10.0 tinyrpc-0.5 tox-2.3.1 txaio-2.5.1 virtualenv-15.0.3 weakreflist-0.3.1 websocket-client-0.37.0 zope.interface-4.3.2
   ```

4. Install Qt5 bindings for Python

   `PyQt5` cannot be installed with `pip`. What we can do is to install the bindings (and `sip`) 
   system-wide and create links from the virtual env:

   ```
   sudo apt-get install python3-pyqt5 qt5-default pyqt5-dev-tools
   ln -s /usr/lib/python2.7/dist-packages/PyQt5/ ~/.virtualenvs/golem-env/lib/python2.7/site-packages/
   ln -s /usr/lib/python2.7/dist-packages/sip.x86_64-linux-gnu.so ~/.virtualenvs/golem-env/lib/python2.7/site-packages/
   ```

5. Run `setup.py`
   ```
   (golem-env)$ python setup.py develop
   ```

6. Run `golemapp`
   ```
   (golem-env)$ golemapp
   ```

That's it!

Useful links: 
* http://docs.python-guide.org/en/latest/dev/virtualenvs/
* http://virtualenvwrapper.readthedocs.org/en/latest/command_ref.html

### Arch Linux (unofficial)
See: https://github.com/golemfactory/golem/wiki/Installation-ArchLinux

### Windows

Please note that these instructions are for the **32-bit** version of [Python 2.7](https://www.python.org/ftp/python/2.7.13/python-2.7.13.msi).

1. OpenSSL libraries (32-bit)

  - Download and extract [OpenSSL libraries](https://indy.fulgan.com/SSL/openssl-1.0.2j-i386-win32.zip) to a known location, e.g. `C:\OpenSSL`.
  - Prepend `C:\OpenSSL` to your `PATH` environment variable. You will have to restart your running command line windows for this change to take effect.


2. Python packages

  - Download and execute the installer for [pywin32](https://sourceforge.net/projects/pywin32/files/pywin32/Build%20220/pywin32-220.win32-py2.7.exe/download).
  - Using command line, go to Golem's project directory and type:

  ```
pip install https://github.com/golemfactory/golem/wiki/wheels/sip-4.19-cp27-cp27m-win32.whl
pip install https://github.com/golemfactory/golem/wiki/wheels/PyQt5-5.7.1-cp27-cp27m-win32.whl
pip install https://github.com/golemfactory/golem/wiki/wheels/OpenEXR-1.2.0-cp27-none-win32.whl
pip install https://github.com/golemfactory/golem/wiki/wheels/pyethash-0.1.23-cp27-cp27m-win32.whl
pip install https://github.com/golemfactory/golem/wiki/wheels/secp256k1-0.13.2-cp27-cp27m-win32.whl
pip install https://github.com/golemfactory/golem/wiki/wheels/devp2p-0.8.0-py2.py3-none-any.whl

pip install -r requirements.txt
```

**Build taskcollector**

1. Open project in VisualStudio:
  - If you don't have installed VS download it for free from [[this site|https://www.visualstudio.com/vs/visual-studio-express/]]
2. Open `taskcollector.sln`
3. Set build type as _Release_
  - In case of error `Error MSB8020 The build tools for v120 (Platform Toolset = 'v120') cannot be found. To build using the v120 build tools, please install v120 build tools.` right click on solution and in _General_ change _Platform Toolset_ to **Visual Studio 2015 (v140)**
  - In case of error `Error LNK1181 cannot open input file '\FreeImage.lib` download package from [[this site|https://sourceforge.net/projects/freeimage/files/Binary%20Distribution/3.17.0/FreeImage3170Win32Win64.zip/download?use_mirror=vorboss]] and extract `FreeImage.lib` to `<golem dir>\apps\rendering\resources\taskcollector\FreeImage\Release` and `FreeImage.dll` to the `<golem dir>\apps\rendering\resources\taskcollector\Release` folder.
__NOTE__ use 32bit libraries
4. Build the project

## Running

1. Setup:

  On **Windows**, run the command line as Administrator and type:

  `python setup.py develop`

  On **Linux**, type in terminal:

  `sudo python setup.py develop`

  In case of **macOS**, run:
  
  `python setup.py develop`

2. Executing Golem does not require elevated privileges and can be simply done by typing:

  `golemapp`

  or:

  `python golemapp.py`

  On **Windows**, run the foregoing commands in **Docker Quickstart Terminal**.

3. Unit tests require additional packages:

  `pip install -r requirements-test.txt`

  To run the tests:

  `python setup.py test`

To run more complicated test with imunes follow instruction from 
[here](https://github.com/golemfactory/golem/wiki/Testing-with-IMUNES).


# Packaging

## Building

If you want to create a stand-alone executable package, you may do so for (64-bit) Linux, Windows and macOS. 

For windows, install the requirements using `pip install -r requirements-winpackager.txt`. For other systems, make sure you have installed the `pyinstaller` python module.

To build the package, run:

   ```
   python setup.py pyinstaller
   ```

The output file and executables will be located in `$GOLEM/dist`.

## Known seeds: 
   - 188.165.227.180:40102
   - 188.165.227.180:40104
   - 94.23.196.166:40102
   - 94.23.196.166:40104
