# Manually installing pyfibot to a virtualenv

## Method 1
``` 
$ git clone git://github.com/lepinkainen/pyfibot.git
$ cd pyfibot
$ python bootstrap.py
``` 
## Method 2
``` 
$ git clone git://github.com/lepinkainen/pyfibot.git
$ cd pyfibot
$ virtualenv --no-site-packages .
$ bin/pip install -r requirements.txt
``` 

Now you can edit the example configuration to suit your needs and rename it to config.yml
``` 
cp example.yml config.yml
$ $EDITOR config.yml
$ ./run.sh
``` 
Now the bot should be up and running.