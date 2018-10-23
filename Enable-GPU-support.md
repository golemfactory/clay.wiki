## Prerequisites

* ubuntu (18.04 recommended)
* nvidia GPU
* nvidia proprietary driver version 396+

## Installation

* Install `nvidia-docker2` package in version `2.0.3+docker17.12.1-1` since it doesn't require `docker-ce || docker-ee` and relies on the `docker.io` package which is present in Ubuntu repository.

* Install Golem [from sources](https://github.com/golemfactory/golem/wiki/Installation-from-source-on-Ubuntu) or from the [installation package](https://github.com/golemfactory/golem/wiki/Installation-on-Ubuntu)

* Run Golem normally and it will build the required docker images if the prerequisites have been satisfied.