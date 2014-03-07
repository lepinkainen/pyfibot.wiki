## Main
<dl>
  <dt>nick</dt>
    <dd><b>Sets nickname for bot.</b></dd>
</dl>

### networks
Dictionary of networks, key is network alias.
<dl>
  <dt>server</dt>
    <dd><b>Hostname / IP-address of to connect to.</b></dd>
  <dt>channels</dt>
    <dd><b>List of channels to join on the network.</b></dd>
  <dt>port</dt>
    <dd>Port to connect to. Default: 6667</dd>
  <dt>nick</dt>
    <dd>Nickname for this server, overrides global nick. Default: Global nick</dd>
  <dt>password</dt>
    <dd>Server password. Default: None</dd>
  <dt>is_ssl</dt>
    <dd>Use SSL for encryption. Default: False</dd>
  <dt>linerate</dt>
    <dd>Sets linerate for bot, determines how many lines per second the bot can output. Default: 1</dd>
  <dt>force_ipv6</dt>
    <dd>Forces IPv6 to be used. If IPv6 address isn't found, connection will fail. Default: False</dd>
  <dt>authname</dt>
    <dd>Name used in authentication. Default: None</dd>
  <dt>authpass</dt>
    <dd>Password/key used for authentication. Default: None</dd>
  <dt>authservice</dt>
    <dd>Authentication service to use. Must be set, otherwise authentication will be passed. Default: None</dd>
  <dt>authcommand</dt>
    <dd>Command string to send to the authentication service. Default: "IDENTIFY %(authname)s %(authpass)s</dd>
  <dt>authdelay</dt>
    <dd>Time to wait before joining the channels after authentication (in seconds). Default: None</dd>
</dl>

### logging
<dl>
  <dt>debug</dt>
    <dd>Use debug-output. Default: False</dd>
</dl>

### module_urltitle
<dl>
  <dt>check_redundant</dt>
    <dd>Uses Levenshtein distance to calculate if title is already in url. If it is, disables output. Default: True</dd>
  <dt>disable</dt>
    <dd>List of channels, where module_urltitle is disabled. Default: None</dd>
  <dt>ignore_urls</dt>
    <dd>List of ignored urls. Default: None</dd>
  <dt>ignore_users</dt>
    <dd>List of users who's links are ignored. Default: None</dd>
  <dt>ebay_appid</dt>
    <dd>Application ID for eBay-handler. Default: Bot's appid</dd>
  <dt>ebay_siteid</dt>
    <dd>Site id for eBay-handler (see <a href="https://developer.ebay.com/DevZone/merchandising/docs/Concepts/SiteIDToGlobalID.html">link</a>). Default: 77 (Germany, for euros)</dd>
  <dt>ebay_currency</dt>
    <dd>eBay handlers output currency marker. Default: 'e'</dd>
</dl>

### module_openweather
<dl>
  <dt>default_location</dt>
    <dd>Default location for weather fetching without arguments. Default: Helsinki</dd>
  <dt>threshold</dt>
    <dd>Threshold for "old data" in minutes, shows measurement time, if older than this. Default: 120</dd>
</dl>

### module_fmi
<dl>
  <dt>api_key</dt>
    <dd>API key to FMI. Default: Bot's API key</dd>
  <dt>default_place</dt>
    <dd>Default location for weather fetching without arguments. Default: Helsinki</dd>
</dl>

### module_wolfram_alpha
<dl>
  <dt>appid</dt>
    <dd>Application ID for Wolfram Alpha (see <a href="http://products.wolframalpha.com/api/documentation.html#1">link</a>). Default: None</dd>
  <dt></dt>
    <dd></dd>
</dl>

# Example configuration
```yaml
nick: pyfibot_test

admins:
  - 'kipe@localhost'

networks:
  ircnet:
    server: localhost
    channels:
      - pyfibot
      - kipen_testi
    linerate: 3
    password: letmein
  nerv:
    server: irc.nerv.fi
    is_ssl: true
    force_ipv6: true
    channels:
      - pyfibot
    authdelay: 0
    authservice: Kipe_
    authname: testi
    authpass: testi2
    authcommand: 'WIHII %(authname)s %(authpass)s'

logging:
  debug: true

module_urltitle:
  check_redundant: false
  twitter_bearer: akljsdkljasndkjansf

module_wolfram_alpha:
  appid: asdasdasdasdasd

module_openweather:
  default_location: Lappeenranta

module_fmi:
  default_place: Lappeenranta
```