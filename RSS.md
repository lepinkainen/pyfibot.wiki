# Overview
This RSS module is still under development. If you do use this module, please share your experience in constructive manner in issue tracker. Goal with this module in future will be separate process fetching RSS feeds and importing it to database, which will be read from bot instance. If this does not satisfy your needs please fork code and rewrite (note that there is different implementations in git backlog).

[Open issues in this module](https://github.com/lepinkainen/pyfibot/issues?labels=module_rss&page=1&state=open)

# Installation
1. Modify configuration file pyfibot/modules/module_rss.conf according to your needs
2. Start pyfibot
3. Execute command .rss add \<url\> in channel where you want the RSS items

# Known defects
* If bot does not start outputting items from first RSS feed try restarting
* Bot does not function normally if you have one instance is in several IRC networks with same channel name
* Several unicode problems
* Bot not saying stuff in the channel even there is printed status 1

# Future functionality
* Full UTF-8 support. Old issue #50 from 2012
* Support for etag and last-modified for feeds. Old issue #39 from 2011 http://www.feedparser.org/docs/http-etag.html
* Support to ask the newest few items from feed. Something like .rss fetch \<id\>