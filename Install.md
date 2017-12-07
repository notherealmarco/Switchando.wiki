# How to install Switchando Automation Server (on any Linux distro)

* Download the [latest build](http://direct.fantasy2001.com/switchando-server-SW-BU4.5b04S.zip)
* Install dependencies: <code>apt-get install mono-complete screen mosquitto mosquitto-clients</code>
* Install [pigpio](http://abyz.co.uk/rpi/pigpio/download.html) library

#### Boot up Switchando Server
<pre>sudo pigpiod #Initialize pigpio_if2 library
mono "HomeAutomation 4 Server.exe"</pre>

You'll be asked for MQTT login (address can be localhost or the RPi's local IP, if your broker does not require login*, just hit enter) and the admin password.<br /><br />
> *If you're following this guide your broker is Eclipse Mosquitto™ which by default does not require login.

> Switchando can run also on non-Raspberry Pi devices (without pigpio installed), just need to add the "--nogpio" parameter, and it will not load pigpio.

## Configure Switchando Server

Type in your browser <code>http://[device-address]:8080</code> and login with "admin" as username and the previously selected password, you'll notice a blank page with a search bar, that's because we don't have any device connected to Switchando.
Now we need to add rooms and devices into rooms, open the page: <code>http://[device-address]:8080/config-index.html</code>

Once added rooms and devices you can click on "Return to home" and you'll have your Switchando Server working!

P.S. in the configuration you may find an option for the "Raspi-Client", you have to change it if you have more than one Raspberry Pi, otherwise just leave it to "local" and you'll use the server's GPIO interface.