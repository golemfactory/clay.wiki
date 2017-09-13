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
https://github.com/golemfactory/golem/wiki/Installation-on-Windows

### macOS
https://github.com/golemfactory/golem/wiki/Installation-on-Mac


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
See: https://github.com/golemfactory/golem/wiki/Installation-from-source-on-Windows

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
