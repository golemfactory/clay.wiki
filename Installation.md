# Getting the code

Clone the repo and fetch the git submodules (currently one at `golem/ethereum/contracts`).

```
git clone git@github.com:imapp-pl/golem.git
git submodule update --init
```

## Ubuntu

### Dependencies

1. Install Qt4 bindings for Python
  - `sudo apt-get install python-qt4`

2. Install OpenExr for Python
  - `sudo apt-get install libopenexr-dev`
  - `sudo pip install openexr`

3.  Install additional libraries: 
  - `sudo apt-get install libffi-dev pkg-config libjpeg-dev libopenexr-dev libssl-dev autoconf libgmp-dev libtool`

4. To run tests install additional libraries:
  - `sudo apt-get install libyaml-dev`

## Ubuntu: Alternative method using virtualenv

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


## Windows

Some precompiled Python packages (for example PyQt4, OpenEXR) can be downloaded from http://www.lfd.uci.edu/~gohlke/pythonlibs/. You'll also need to install `OpenSSL` dll's, `pycrypto` requires them.

Install also ethash manually:
```
pip install https://github.com/chfast/ethash/releases/download/v23.1/pyethash-0.1.28-cp27-none-win32.whl
```
