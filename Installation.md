# Running from package

1. Install Docker

   Follow the official Docker installation guide for your operating system: https://docs.docker.com/engine/installation/

2. Download the latest Golem package for your operating system from Dropbox (https://www.dropbox.com/sh/b6bhcav47komg59/AAA1Jm80ImmU66XdjVD_Sz3ra?dl=0)

3. Extract golem package.  

4. In terminal, go to the package directory and run application. The runner script may do some additional work on the first run. This process should take up to few minutes.

   - **On Windows**

      Open Docker Quickstart Terminal and write:

       `cd <unix path to the extracted golem packaged>`

       `./golem.cmd --gui`
      
      **Important!** Docker Quickstart Terminal uses path in Unix format, ie. if you're extracted your package to `C:\Program Files\golem\` you should write: `cd /c/Program\ Files/golem`. Try using Tab for autocompletion. 

     _Optional: you can run Golem from command line. To do this follow the proper instruction that allows to run Docker from command line: https://docs.docker.com/engine/installation/windows/. After that you can use cmd.exe and windows path instead of Docker Quickstart Terminal. Open cmd.exe and write `cd <path to the extracted golem pakcage>` and then `golem.cmd --gui`._

   - **On Linux**

     In terminal write: 

     `cd <path to the extracted packaged>`

     `sudo ./golem.sh --gui`

     _Optional: if you don't want to use `sudo` then create Docker group and add your user to this group. Follow the instruction from: (https://docs.docker.com/engine/installation/linux/ubuntulinux/)._

5. To compute tasks from the network you may want to increase limits in provider section. To do so: open `Preferences`, choose `Provider` tab, increase `max resource size` and `max memory usage` and then click `Change`. 

# Runing from the source

## Getting the code

Clone the repo and fetch the git submodules (currently one at `golem/ethereum/contracts`).

```
git clone git@github.com:imapp-pl/golem.git
git submodule update --init
```

## Prerequisites

### Docker

Follow the official Docker installation guide for your operating system: https://docs.docker.com/engine/installation/

If you're not on Linux, you might prefer to run Golem in a Docker Quickstart Terminal.

### IPFS

Install and run the IPFS daemon as instructed in https://ipfs.io/docs/install/

Don't forget to keep the daemon up and running while using Golem.

## System setup

### Ubuntu

**Dependencies**

1. Install Qt4 bindings for Python
  - `sudo apt-get install python-qt4`

2. Install OpenExr for Python
  - `sudo apt-get install libopenexr-dev`
  - `sudo pip install openexr`

3. Install additional libraries: 
  - `sudo apt-get install libffi-dev pkg-config libjpeg-dev libopenexr-dev libssl-dev autoconf libgmp-dev libtool`
  - `sudo pip install service-identity`

4. To run tests install additional libraries:
  - `sudo apt-get install libyaml-dev`

If you run into import problems, e.g. `ImportError: cannot import name keccak`, run:
  - `sudo apt-get remove python-crypto`
  - `sudo pip install --upgrade pycryptodome`

### Ubuntu: Alternative method using virtualenv

Steps 1 and 2 below are covered in more detail here: http://docs.python-guide.org/en/latest/dev/virtualenvs/.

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
   (golem-env)$ pip install bitcoin ipaddr netifaces OpenEXR peewee Pillow  psutil pycrypto pyelliptic pysha3 pystun qt4reactor requests rlp Twisted
   ```
   The following versions got installed on my system (xubuntu 15.04):
   ```
   Successfully installed OpenEXR-1.2.0 Pillow-3.0.0 Twisted-15.4.0 bitcoin-1.1.39 ipaddr-2.1.11 netifaces-0.10.4 peewee-2.7.1 psutil-3.2.2 pycrypto-2.6.1 pyelliptic-1.5.7 pysha3-0.3 pystun-0.1.0 qt4reactor-1.6 requests-2.8.1 rlp-0.4.3 zope.interface-4.1.3
   ```
4. Install Qt4 bindings for Python

   `PyQt4` cannot be installed with `pip`. What we can do is to install the bindings (and `sip`) 
   system-wide and create links from the virtual env:

   ```
   (golem-env)$ sudo apt-get install python-qt4
   (golem-env)$ ln -s /usr/lib/python2.7/dist-packages/PyQt4/ ~/.virtualenvs/golem-env/lib/python2.7/site-packages/
   (golem-env)$ ln -s /usr/lib/python2.7/dist-packages/sip.so ~/.virtualenvs/golem-env/lib/python2.7/site-packages/ 
   (golem-env)$ ln -s /usr/lib/python2.7/dist-packages/sip.x86_64-linux-gnu.so ~/.virtualenvs/golem-env/lib/python2.7/site-packages/
   ```

5. Add `golemPy` to the Python path

   ```
   (golem-env)$ add2virtualenv <path-to-golem-repo>/poc/golemPy
   ```

That's it!

Useful links: 
* http://docs.python-guide.org/en/latest/dev/virtualenvs/
* http://virtualenvwrapper.readthedocs.org/en/latest/command_ref.html


### Windows

Some precompiled Python packages (for example PyQt4, OpenEXR) can be downloaded from http://www.lfd.uci.edu/~gohlke/pythonlibs/. You'll also need to install `OpenSSL` dll's, `pycryptodome` requires them.

Install also ethash manually:
```
pip install https://github.com/chfast/ethash/releases/download/v23.1/pyethash-0.1.28-cp27-none-win32.whl
```

# Packaging

## Building

If you want to create a stand-alone Golem executable package, you may do so for (64-bit) Linux, Windows and OS X. Make sure that you:

1. Have all the prerequisites and libraries in place.

2. Checked out the `packaging` branch.

3. Have the `cx_Freeze>=5.0` python module installed. If not, download and extract sources from https://bitbucket.org/anthony_tuininga/cx_freeze/downloads and run
   ```
   sudo python setup.py install
   ```
4. Copied the `$GOLEM/scripts/packaging/cx_Freeze/initscripts/ConsoleCustom.py` to your `cx_Freeze/initscripts` module directory. To find out where it is located, type the following in terminal:

   ```
   python -c "import cx_Freeze; print cx_Freeze.__file__"
   ```

To build the executable, simply run 
```
python setup.py pack
```
A `golem-[platform].zip` package will be created in `$GOLEM/build`.

Take a look at the contents of `$GOLEM/scripts/packaging/runner`. Helper scripts located there start and configure the package on the first run.

## Known seeds: 
   - 52.37.205.43:40102