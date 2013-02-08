# Manually installing pyfibot to a virtualenv

## Method 1

  # git clone git@github.com:lepinkainen/pyfibot.git
  # cd pyfibot
  # python bootstrap.py

## Method 2

  # git clone git@github.com:lepinkainen/pyfibot.git
  # cd pyfibot
  # virtualenv --no-site-packages .
  # bin/pip install pyyaml twisted requests imdbpy beautifulsoup pyopenssl
  # ./run.sh

Now the bot will generate a basic config for you

  # mv bot.config.example bot.config
  # $EDITOR bot.config
  # mv bot.config pyfibot/
  # ./run.sh

Now the bot should be up and running.