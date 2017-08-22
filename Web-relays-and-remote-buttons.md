# What is a web relay?
A web relay is a relay that works with non-Raspberry Pi devices.

## How can I use it?
Just implement the following HTTP API on your non-Raspberry.

events:
### Successfully connected to WiFi
Make a web request to the server's HTTP API:
<code>server-ip:port/interface=web_relay&online=<b>web relay's ID</b>@local IP address&password=<b>password</b>

### Switch on
When 

<code>server-ip:port/interface=web_relay&online=<b>web relay's ID</b>@local IP address&password=<b>password</b>