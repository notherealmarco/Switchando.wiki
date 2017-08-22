# What is a web relay?
A web relay is a relay that works with non-Raspberry Pi devices.

## How can I use it?
Just implement the following HTTP API on your non-Raspberry or use a pre made code.

# Premade codes

|               | download and tutorial | Developer |
| ------------- | ------------- |-----|
|Sonoff sketch|not available yet|Dev name|
|Coming soon|||

# API Events:
### Successfully connected to WiFi
Make a web request to the server's HTTP API:
<code>server-ip:port/interface=web_relay&online=<b>web relay's ID</b>@<b>local IP address</b>&password=<b>password</b></code>

### Switch on
Switch on the web relay event:
<code>http://webrelay-ip/HomeAutomation/<b>web relay's ID</b>/on</code>

### Switch off
Switch off the web relay event:
<code>http://webrelay-ip/HomeAutomation/<b>web relay's ID</b>/on</code>

Remember that switch on and off commands will be sent from HomeAutomation Server.

# Remote buttons
To implement remote buttons, look at the [HTTP API Documentation](HTTP-API-Documentation).