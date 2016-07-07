# Manually installing pyfibot to a virtualenv

## Preconditions
You'll need a few system packages to install the bot; `build-essential` and `python-dev` to install Twisted. 
To fetch the bot from GitHub, `git` is required. The rest are libraries used to build some of the packages installed via pip.

You can install them all with: 
``` 
sudo apt-get install git build-essential python-dev python-pip python-virtualenv libxml2-dev libxslt-dev libssl-dev zlib1g-dev libyaml-dev libffi-dev
``` 

## Install
Clone pyfibot from GitHub, setup virtualenv, upgrade tools and install requirements.
``` 
$ git clone https://github.com/lepinkainen/pyfibot.git
$ cd pyfibot
$ virtualenv --no-site-packages .
$ bin/pip install --upgrade pip setuptools
$ bin/pip install -r requirements.txt
``` 

## Starting the bot
Now you can edit the [example configuration](https://github.com/lepinkainen/pyfibot/blob/master/example.yml) to suit your needs and rename it to config.yml
``` 
$ cp example.yml config.yml
$ $EDITOR config.yml
$ ./run.sh
``` 
Now the bot should be up and running.

# Running with docker

Edit the [example configuration](https://github.com/lepinkainen/pyfibot/blob/master/example.yml) file and save it to the docker host.

Get the docker image:
```
docker pull lepinkainen/pyfibot
```

Run it:
```
docker run -v /path/to/config.yml/:/config lepinkainen/pyfibot
```

Done!
