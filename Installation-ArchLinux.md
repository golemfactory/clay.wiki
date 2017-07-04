WARNING WARNING WARNING

This is an unofficial guide done some of the Golem interns. 
Arch Linux is not supported officially. Anyway, if you encounter troubles, feel free to raise an issue and mention @marmistrz. 

You have been warned. Proceed on your own risk.

## Prerequisites
I assume that you have installed the `base-devel` group. 
```
pacman -S python2-virtualenv openexr openssl-1.0
```
## Setup
Create a virtualenv 
```
virtualenv2 golem
```
and download the sources
```
cd golem
git clone ...
```
finally, activate the virtualenv
```
source bin/activate
```