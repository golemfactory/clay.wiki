## Get the code

Clone the repo

```
  git clone https://github.com/golemfactory/golem.git
```

Command line developer tools are required and may be proposed by macOS.
When required, just follow the instructions.

## Setup your system

### Mac OS X Sierra and higher

**Install dependencies**

1. Install Homebrew `https://brew.sh`, if required:
```
  /usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```

2. Install Python 3 with `brew`:
```
  brew unlink python
  brew install https://raw.githubusercontent.com/Homebrew/homebrew-core/f2a764ef944b1080be64bd88dca9a1d80130c558/Formula/python.rb
  brew switch python 3.6.5_1
```

3. Update pip, setuptools, and wheel:
```
  pip3 install --upgrade pip setuptools wheel
```

4. Install software, drivers and libraries with `brew`:  
```
  brew tap caskroom/cask
  brew cask install docker
  brew install openexr
  brew install freeimage
  brew install gmp
  brew install golemfactory/hyperg/hyperg
  brew install ethereum/ethereum/ethereum
```

5. pull docker images

source: https://stackoverflow.com/a/44719239/3805131

Launch the **Docker** app. Click next. It will ask for privileged access. Confirm. A whale icon should appear in the top bar. Click it and wait for "Docker is running" to appear and after that:

```
docker image pull golemfactory/base:1.2
docker image pull golemfactory/blender:1.4
```

6. install the `rust` language compiler

Go to https://www.rust-lang.org/tools/install and choose your preferred installation method.

Or, alternatively, just go with the default:

```
curl https://sh.rustup.rs -sSf | sh
```

## Prepare stuff for development

**Prepare virtual environment**

1. Install virtualenv
```
  pip3 install virtualenv
```

2. Create a virtual environment
```
  virtualenv venv
```

3. Switch to the virtual environment and test whether Python 3 has been activated
```
  source venv/bin/activate
  which python
  python --version
```

**Install requirements**

1. Install requirements for development

```
  pip install -r requirements.txt
```

2. Install requirements for testing

```
  pip install -r requirements-test.txt
```

**Run Docker for Mac**


## Run

1. First, `setup.py`

```
  python setup.py develop
```

2. Second, `golemapp.py`

```
  python golemapp.py
```

**That's it!**

** If you want to install GUI please follow [this instructions](https://github.com/golemfactory/golem-electron#wrench-installation)**  
