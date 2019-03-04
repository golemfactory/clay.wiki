## Getting the code

Clone the repo

```
git clone https://github.com/golemfactory/golem.git
```

## System setup

### 1. Install additional libraries
```
sudo apt install openssl python3-dev libffi-dev pkg-config libjpeg-dev \
    libopenexr-dev libssl-dev autoconf libgmp-dev \
    libfreeimage-dev libtool python3-netifaces python3-psutil build-essential \
    python3-pip rustc cargo

```

### 2. Install Docker

Follow the instructions for [Docker CE installation](https://docs.docker.com/install/linux/docker-ce/ubuntu/).

To enable access to Docker engine on your machine, add yourself to `docker` group:

```
sudo usermod -a -G docker $USER
```

and restart the system for changes to take effect.

### _3. Optional: Install Python virtualenv_

Steps 4., 5. and 6. use pip and Python to install dependencies and set up your development environment.
By default, the system installation of Python is used, installing all of Golem's dependencies in a system-wide manner.
Using a Python virtual environment allows you to create an isolated Python installation which will be used specifically with Golem.

For more details on Python virtual envs take a look [here](https://docs.python-guide.org/dev/virtualenvs/).

**3a.** Install `virtualenv` and `virtualenvwrapper`:

   ```
   sudo pip3 install virtualenv virtualenvwrapper
   source /usr/local/bin/virtualenvwrapper.sh
   ```
   The script `virtualenvwrapper.sh` provides additional commands that we'll use below.

**3b.** Create a virtual env:

   ```
   mkvirtualenv --python=$(which python3) golem-env
   ```
   This creates `~/.virtualenvs/golem-env`.
   At this point `(golem-env)` should appear at the beginning of your prompt.
   If you need to enable the virtual env manually just type:
   ```
   workon golem-env
   ```

### 4. Install additional Python libraries
This step needs to be run from the Golem source directory.

```
pip3 install -r requirements.txt
```

In case the installation fails with a `403 Client Error: SSL is required` error, you need to re-install pip with `pip3 install --upgrade pip`.

### 5. Run setup
This step needs to be run from the Golem source directory.

```
python3 setup.py develop --prefix=$HOME/.local
```

### _6. Optional: Install test dependencies_
In order to run unit and integration tests you need to install test-specific dependencies.
This step needs to be run from the Golem source directory.

```
pip3 install --user -r requirements-test.txt
```

If you run into import problems, e.g. `ImportError: cannot import name keccak`, run:
  - `sudo apt-get remove python-crypto`
  - `sudo pip install --upgrade pycryptodome`

### 7. Install HyperG
**7a.** Downloading binaries

Download the latest Linux release [here](https://github.com/mfranciszkiewicz/golem-hyperdrive/releases).
Extract the archive to a directory of your choosing, for example:
```
tar xzf hyperg_0.2.10_linux-x64.tar.gz $HOME/.local/bin/
```

**7b.** Adding HyperG to PATH

HyperG needs to be available on your system's PATH. Considering the example above, the directory `$HOME/.local/bin` should already be included in PATH (this depends on your Ubuntu version, you can run `echo $PATH` to verify).

If your HyperG directory is not included in PATH, you need to add it manually. For example, this can be done by adding the below line to `$HOME/.profile` (this assumes you're using `bash` as your shell, which is the default on Ubuntu):
```
export PATH="$PATH:<path_to_your_hyperg_directory>"
```

### Done!
You are now ready to run Golem!
To do so, either start the [Golem Electron app](https://github.com/golemfactory/golem-electron) or start Golem manually from its source directory:

```
./golemapp.py
```

For information on how to interact with Golem from the CLI, please take a look at [this page](https://github.com/golemfactory/golem/wiki/Command-Line).