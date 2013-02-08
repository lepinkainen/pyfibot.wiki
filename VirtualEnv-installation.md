# Manually installing pyfibot to a virtualenv

## Method 1

  1. git clone git@github.com:lepinkainen/pyfibot.git
  2. cd pyfibot
  3.  python bootstrap.py

## Method 2

  1. git clone git@github.com:lepinkainen/pyfibot.git
  2. cd pyfibot
  3. virtualenv --no-site-packages .
  4. bin/pip install pyyaml twisted requests imdbpy beautifulsoup pyopenssl
  5. ./run.sh

Now the bot will generate a basic config for you

  1. mv bot.config.example bot.config
  2. $EDITOR bot.config
  3. mv bot.config pyfibot/
  4. ./run.sh

Now the bot should be up and running.