WARNING WARNING WARNING

This is an unofficial guide done some of the Golem interns. 
Arch Linux is not supported officially. Anyway, if you encounter troubles, feel free to raise an issue and mention @marmistrz. 

You have been warned. Proceed on your own risk.

# Installing through virtualenv

## Prerequisites
I assume that you have installed the `base-devel` group. We'll use a system-wide PyQt5 version. We need both `python2-pyqt5` and `python-pyqt5` since the install scripts have `pyrcc5` hardcoded (see issue #1201).
```
pacman -S python2-virtualenv openexr openssl-1.0 freeimage python2-pyqt5 python-pyqt5 geth
```
Besides, setup Docker: https://wiki.archlinux.org/index.php/Docker
Install HyperG (I put it into my virtualenv): https://github.com/golemfactory/golem/wiki/Installation#dependencies

## Setup the environment
Create a virtualenv. We'll use `--system-site-packages` for PyQt5.
```
virtualenv2 --system-site-packages golem
```
and download the sources
```
cd golem
git clone ...
```
finally, activate the virtualenv and enter the repository
```
source bin/activate
cd golem
```

## Install the dependencies
We have OpenSSL in Arch Linux but the version of python-cryptography (and some other libs) golem uses requires OpenSSL 1.0 (they are not compatible). Thus, we need to pass extra flags to pip but it's not so easy as it seems at the first sight.
First, we issue the usual `pip install`. **This will fail, and we expect this**. 
```
pip install -r requirements.txt
```
Then, we run `pip` with additional options to build those packages, which have failed due to the OpenSSL version mismatch
```
pip install --global-option=build_ext --global-option="-I/usr/include/openssl-1.0" --global-option="-L/usr/lib/openssl-1.0" -r requirements.txt
```

## Compile golem
```
python setup.py develop
```

## Final patches
We'll need to patch pyelliptic to use OpenSSL 1.0
```
sed "s%ctypes.util.find_library('crypto')%'/usr/lib/openssl-1.0/libcrypto.so'%" -i "$VIRTUAL_ENV/lib/python2.7/site-packages/pyelliptic/openssl.py"
```

# Installing through PKGBUILD
Currently not done. Feel free to tweak this abandoned PKGBUILD: https://gist.github.com/marmistrz/6eb261cf2c4ebd31ee369eac05e3d48f