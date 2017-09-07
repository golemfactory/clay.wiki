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
See the instructions here: https://github.com/golemfactory/golem/wiki/Installation-on-Windows

### macOS
Type in terminal
1. `brew tap caskroom/cask`
2. `brew tap golemfactory/golem`
3. `brew cask install golem`
4. `sudo chown root:wheel $(brew --prefix)/opt/docker-machine-driver-xhyve/bin/docker-machine-driver-xhyve`
5. `sudo chmod u+s $(brew --prefix)/opt/docker-machine-driver-xhyve/bin/docker-machine-driver-xhyve`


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
### Ubuntu
See: https://github.com/golemfactory/golem/wiki/Installation-from-source-on-Ubuntu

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
