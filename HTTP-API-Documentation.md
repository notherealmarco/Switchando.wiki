# HomeAutomation 4.5 HTTP API

HomeAutomation's API provides you full control to HomeAutomation Server.
With this API you can create your own client with your own UI to control HomeAutomation.

# How it works

This API is based on HTTP/GET requests, every request is following this format: <code><b>http/https</b>://<b>server-ip</b>:<b>port</b>/api?interface=<b>sub API*</b>& <b>method and parameters</b></code>

*This API is organized in different sub APIs (or modules), every module has got his own methods (you can lean more about the structure by visiting the %work in progress% page).

# Index

Thease are all the modules's API

* Get data API
* RGB Lights API
* W (PWM single channel) Lights API
* Relays API
* Buttons API (for remote buttons only, please look at the %remoterelay% page)
* Configuration API

## Get data API

This module provides you all the data of the Server, like for example the current color of an RGB light, or if a relay is on or off.
All the data are provided in JSON.

### API methods
This API is the only one who (for now) is not using the format of the other requests.

* Get all the rooms with all the HomeAutomation device's data
* Get all the HomeAutomation device's data (without rooms)
* Get all the HomeAutomation switchable device's (devices that can be switched on and off) data (without rooms)
* Get all the connected Raspi-Client

### Get rooms
<code><b>server-ip</b>:<b>port</b>/api?get=rooms&password=<b>password</b></code>

### Get devices
<code><b>server-ip</b>:<b>port</b>/api?get=devices&password=<b>password</b></code>

### Get switchable devices
<code><b>server-ip</b>:<b>port</b>/api?get=switchabledevices&password=<b>password</b></code>

### Get Raspi-Clients
<code><b>server-ip</b>:<b>port</b>/api?get=clients&password=<b>password</b></code>

## RGB Lights API
This API allows you to control every RGB light in HomeAutomation.

### API methods
* Change RGB color
* Set on / off
* Dimm the light

### Change color
<code><b>server-ip</b>:<b>port</b>/api?interface=light_rgb&R=<b>R</b>&G=<b>G</b>&B=<b>B</b>&dimmer=<b>dimmer</b>&password=<b>password</b></code>

| Parameter     | Description   |Type |
| ------------- | ------------- |-----|
| R, G and B    | RGB values    |Byte |
| Dimmer        | Fade animation's duration (can be 0) |Unsinged Int32 |
| Password      | Server's password |String |

### Set color from name
<code><b>server-ip</b>:<b>port</b>/api?interface=light_rgb&color=<b>color</b>&dimmer=<b>dimmer</b>&password=<b>password</b></code>

| Parameter     | Description   |Type |
| ------------- | ------------- |-----|
| Color         | Name of the color (English only for OB1RC1, other versions supports custom names) |String |
| Dimmer        | Fade animation's duration (can be 0) |Unsinged Int32 |
| Password      | Server's password |String |

### Dimm the light
<code><b>server-ip</b>:<b>port</b>/api?interface=light_rgb&percentage=<b>dimm_percentage</b>&dimmer=<b>dimmer</b>&password=<b>password</b></code>

| Parameter     | Description   |Type |
| ------------- | ------------- |-----|
|dimm_percentage| Percentage of dimming (for example 40 means 40%), returns 100% on every color change |Byte |
| Dimmer        | Fade animation's duration (can be 0) |Unsinged Int32 |
| Password      | Server's password |String |


# WORK IN PROGRESS