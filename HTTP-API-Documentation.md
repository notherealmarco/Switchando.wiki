# HomeAutomation v4 HTTP API

## THIS IS THE OLD (OB1RC2 AND LOWER) API AND IS NOT WORKING ANYMORE, WE'RE WRITING THE DOC FOR THE NEW API, PLEASE BE PATIENT.

HomeAutomation's API provides you full control to HomeAutomation Server.
With this API you can create your own client with your own UI to control HomeAutomation.

# How it works

This API is based on HTTP/GET requests, every request is following this format: <code><b>https</b>://<b>server-ip</b>:<b>port</b>/api?interface=<b>{sub API and methods}</b></code>

The protocol by default is HTTP, read the [how to configure an SSL certificate](How-to-configure-an-SSL-certificate) page.

*This API is organized in different sub APIs (or modules), every module has got his own methods (you can learn more about the structure by visiting the _work in progress_ page).

# Index

These are all the modules's API

* [GET data API](HTTP-API-Documentation#get-data-api)
* [RGB Lights API](HTTP-API-Documentation#rgb-lights-api)
* [W (PWM single channel) Lights API](HTTP-API-Documentation#w-lights-api)
* [Relays API](HTTP-API-Documentation#relays-api)
* [Buttons API](HTTP-API-Documentation#buttonss-api) (for remote buttons only, please look at the [remote relay](Web-relays-and-remote-buttons) page)
* [Configuration API](HTTP-API-Documentation#configuration-api)

## GET data API

This module provides you all the data of the Server, like for example the current color of an RGB light, or if a relay is on or off.
All the data are provided in JSON.

### API methods
This API is the only one who (for now) is not using the format of the other requests.

* [Get all the rooms with all the HomeAutomation device's data](HTTP-API-Documentation#rooms)
* [Get all the HomeAutomation device's data without rooms](HTTP-API-Documentation#devices)
* [Get all the HomeAutomation switchable device's (devices that can be switched on and off) data](HTTP-API-Documentation#switchable-devices)
* [Get all the connected Raspi-Client](HTTP-API-Documentation#raspi-clients)

### Rooms
<code><b>server-ip</b>:<b>port</b>/api?get=rooms&password=<b>password</b></code>

Room json data:

| Parameter     | Description   |Type |
| ------------- | ------------- |-----|
| Name          | Name of the room    |String |
| FriendlyNames | Aliases of the name |String[] |
| Objects       | Devices in the room (see the next paragraph) |IObject[] |
| Hidden        | Tells to the client if a room should be shown |Boolean |

### Devices
<code><b>server-ip</b>:<b>port</b>/api?get=devices&password=<b>password</b></code>

IObject json data:

| Parameter     | Description   |Type |
| ------------- | ------------- |-----|
| Name          | Name of the device  |String |
| FriendlyNames | Aliases of the name |String[] |
| Description   | What the devices is/do in real life |String |
| ObjectType    | What device is (e.g. an RGB light or a relay) |Integer |

Remember that every device has got his own properties, thease are the properties that every device has got.

### Switchable devices
<code><b>server-ip</b>:<b>port</b>/api?get=switchabledevices&password=<b>password</b></code>

ISwitchableObject json data:

| Parameter     | Description   |Type |
| ------------- | ------------- |-----|
| Name          | Name of the device  |String |
| FriendlyNames | Aliases of the name |String[] |
| Description   | What the devices is/do in real life |String |
| Switch        | Is the device on or off? |Boolean |
| ObjectType    | What device is (e.g. an RGB light or a relay) |Integer |

Remember that every device has got his own properties, thease are the properties that every device has got, and a ISwitchableObject can be parsed into an IObject.

### Raspi-Clients
<code><b>server-ip</b>:<b>port</b>/api?get=clients&password=<b>password</b></code>

Client json data:

| Parameter     | Description   |Type |
| ------------- | ------------- |-----|
| Name          | Name of the Raspi-Client |String |
| PigpioID      | ID of pigpio library (is always 0) |Unsigned Int32 |
| Connected     | Is the Raspi-Client online? |Boolean |

## RGB Lights API
This API allows you to control every RGB light in HomeAutomation.

### JSON structure

| Parameter     | Description   |Type |
| ------------- | ------------- |-----|
| Name          | Name of the device  |String |
| FriendlyNames | Aliases of the name |String[] |
| Description   | What the devices is/do in real life |String |
| Switch        | Is the device on or off? |Boolean |
| ObjectType    | What device is (e.g. a light or a relay) (lights are 0) |Integer |
| LightType     | What light is (ObjectType is the same for all the lights) (RGB is 0) |Integer |
| PinR          | Red GPIO pin    |Unsigned Int32 |
| PinG          | Green GPIO pin  |Unsigned Int32 |
| PinB          | Blue GPIO pin   |Unsigned Int32 |
| ValueR        | Red RGB value   |Unsigned Int32 |
| ValueG        | Green RGB value |Unsigned Int32 |
| ValueB        | Blue RGB value  |Unsigned Int32 |
| Brightness    | % of brightness (returns 100% on every color change) |Unsigned Int32 |
| ClientName    | Raspi-Client's name |String |

### API methods
* [Change RGB color](HTTP-API-Documentation#change-color)
* [Set on / off](HTTP-API-Documentation#set-color-from-name)
* [Dimm the light](HTTP-API-Documentation#dimm-the-light)

### Change color
<code><b>server-ip</b>:<b>port</b>/api?interface=light_rgb&objname=<b>objname</b>&R=<b>R</b>&G=<b>G</b>&B=<b>B</b>&dimmer=<b>dimmer</b>&password=<b>password</b></code>

| Parameter     | Description   |Type |
| ------------- | ------------- |-----|
| objname       | Name of the light |String |
| R, G and B    | RGB values    |Byte |
| Dimmer        | Fade animation's duration (can be 0) |Unsinged Int32 |
| Password      | Server's password |String |

### Set color from name
<code><b>server-ip</b>:<b>port</b>/api?interface=light_rgb&objname=<b>objname</b>&color=<b>color</b>&dimmer=<b>dimmer</b>&password=<b>password</b></code>

| Parameter     | Description   |Type |
| ------------- | ------------- |-----|
| objname       | Name of the light |String |
| Color         | Name of the color (English only for OB1RC1, other versions supports custom names) |String |
| Dimmer        | Fade animation's duration (can be 0) |Unsinged Int32 |
| Password      | Server's password |String |

### Dimm the light
<code><b>server-ip</b>:<b>port</b>/api?interface=light_rgb&objname=<b>objname</b>&percentage=<b>dimm_percentage</b>&dimmer=<b>dimmer</b>&password=<b>password</b></code>

| Parameter     | Description   |Type |
| ------------- | ------------- |-----|
| objname       | Name of the light |String |
|dimm_percentage| Percentage of dimming (for example 40 means 40%), returns 100% on every color change |Byte |
| Dimmer        | Fade animation's duration (can be 0) |Unsinged Int32 |
| Password      | Server's password |String |

### Set on / off
<code><b>server-ip</b>:<b>port</b>/api?interface=light_rgb&objname=<b>objname</b>&switch=<b>status</b>&password=<b>password</b></code>

| Parameter     | Description   |Type |
| ------------- | ------------- |-----|
| objname       | Name of the light |String |
| Status        | true for on, false for off |Boolean |
| Password      | Server's password |String |

## W Lights API
This API allows you to control every W light (or any PWM single-channel device) in HomeAutomation.

### JSON structure

| Parameter     | Description   |Type |
| ------------- | ------------- |-----|
| Name          | Name of the device  |String |
| FriendlyNames | Aliases of the name |String[] |
| Description   | What the devices is/do in real life |String |
| Switch        | Is the device on or off? |Boolean |
| ObjectType    | What device is (e.g. a light or a relay) (lights are 0) |Integer |
| LightType     | What light is (ObjectType is the same for all the lights) (W lights are 1) |Integer |
| Pin           | GPIO pin    |Unsigned Int32 |
| Value         | PWM value (brightness from 0 to 255)   |Unsigned Int32 |
| Brightness    | % of brightness (returns 100% on every value change) |Unsigned Int32 |
| ClientName    | Raspi-Client's name |String |

### API methods
* [Change brightness (PWM duty-cycle)](HTTP-API-Documentation#change-brightness)
* [Set on / off](HTTP-API-Documentation#set-on--off-1)
* Dimm the light (a bit useless, works like RGB's one)

### Change brightness
<code><b>server-ip</b>:<b>port</b>/api?interface=light_w&objname=<b>objname</b>&W=<b>brightness</b>&dimmer=<b>dimmer</b>&password=<b>password</b></code>

| Parameter     | Description   |Type |
| ------------- | ------------- |-----|
| objname       | Name of the light |String |
| brightness    | Brightness (from 0 to 255) |Byte |
| Dimmer        | Fade animation's duration (can be 0) |Unsinged Int32 |
| Password      | Server's password |String |

### Set on / off
<code><b>server-ip</b>:<b>port</b>/api?interface=light_w&objname=<b>objname</b>&switch=<b>status</b>&password=<b>password</b></code>

| Parameter     | Description   |Type |
| ------------- | ------------- |-----|
| objname       | Name of the light |String |
| Status        | true for on, false for off |Boolean |
| Password      | Server's password |String |

## Relay's API
This API allows you to switch on and off a relay.
For web relays see [this page](Web-relays-and-remote-buttons).

### JSON structure

| Parameter     | Description   |Type |
| ------------- | ------------- |-----|
| Name          | Name of the device  |String |
| FriendlyNames | Aliases of the name |String[] |
| Description   | What the devices is/do in real life |String |
| Eanbled       | Is the relay on or off? |Boolean |
| ObjectType    | What device is (e.g. a light or a relay) (relays are 2) |Integer |
| Pin           | GPIO pin    |Unsigned Int32 |
| ClientName    | Raspi-Client's name |String |

### Set on / off
<code><b>server-ip</b>:<b>port</b>/api?interface=relay&objname=<b>objname</b>&switch=<b>status</b>&password=<b>password</b></code>

| Parameter     | Description   |Type |
| ------------- | ------------- |-----|
| objname       | Name of the relay |String |
| Status        | true for on, false for off |Boolean |
| Password      | Server's password |String |

## Buttons's API
This API allows you to switch on and off remote buttons on non-Raspberry Pi platforms (such as Arduino or ESP8266)

### Button JSON structure

| Parameter     | Description   |Type |
| ------------- | ------------- |-----|
| Name          | Name of the device  |String |
| ObjectType    | What device is (e.g. a light or a relay) (buttons are 4) |Integer |
| Pin           | GPIO pin    |Unsigned Int32 |
| ClientName    | Raspi-Client's name |String |
| IsRemote      | Is the button on a Raspi-Client (false) or on a non-Raspberry Pi board (true)? |Boolean |
| Commands      | Execute API commands on every click |String[] |
| Objects       | Switch on and off any switchable device |ISwitchableDevices[] |

Remember that if IsRemote is true, ClientName will always be "local".

### Switch button JSON structure

| Parameter     | Description   |Type |
| ------------- | ------------- |-----|
| Name          | Name of the device  |String |
| ObjectType    | What device is (e.g. a light or a relay) (switch buttons are 5) |Integer |
| Pin           | GPIO pin    |Unsigned Int32 |
| ClientName    | Raspi-Client's name |String |
| IsRemote      | Is the button on a Raspi-Client (false) or on a non-Raspberry Pi board (true)? |Boolean |
| CommandsOn    | Execute API commands on every switch on |String[] |
| CommandsOff   | Execute API commands on every switch off |String[] |
| Objects       | Switch on and off any switchable device |ISwitchableDevices[] |

### API methods
* [Click a button](HTTP-API-Documentation#click-a-button)
* [Switch (on / off) a switch button](HTTP-API-Documentation#switch-a-switch-button)

### Click a button
<code><b>server-ip</b>:<b>port</b>/api?interface=button&objname=<b>objname</b>&switch=true&password=<b>password</b></code>

| Parameter     | Description   |Type |
| ------------- | ------------- |-----|
| objname       | Name of the button |String |
| Password      | Server's password |String |

### Switch a switch button
<code><b>server-ip</b>:<b>port</b>/api?interface=switch_button&objname=<b>objname</b>&switch=<b>status</b>&password=<b>password</b></code>

| Parameter     | Description   |Type |
| ------------- | ------------- |-----|
| objname       | Name of the switch |String |
| Status        | true for on, false for off |Boolean |
| Password      | Server's password |String |

## Configuration API
This API allows you to create new HomeAutomation devices.

### API methods
* [Add a new room](HTTP-API-Documentation#add-a-new-room)
* [Remove a room (with all the devices in it)](HTTP-API-Documentation#remove-a-room)
* [Add an RGB light](HTTP-API-Documentation#add-a-new-rgb-light)
* [Add a W light](HTTP-API-Documentation#add-a-new-w-light)
* [Add a relay](HTTP-API-Documentation#add-a-new-relay)
* [Add a remote web relay (like Sonoff, ESP8266, Arduino)](HTTP-API-Documentation#add-a-new-web-relay)
* [Add a button](HTTP-API-Documentation#add-a-new-button)
* [Add a switchable device to a button](HTTP-API-Documentation#add-a-device-to-a-button)
* [Add an API command to a button](HTTP-API-Documentation#add-an-api-command-to-a-button)
* [Add a switch button](HTTP-API-Documentation#add-a-new-switch-button)
* [Add a switchable device to a switch button](HTTP-API-Documentation#add-a-device-to-a-switch-button)
* [Add an API command to a switch button](HTTP-API-Documentation#add-an-api-command-to-a-switch-button)
* [Remove a device](HTTP-API-Documentation#remove-a-device)

### Add a new room
<code><b>server-ip</b>:<b>port</b>/api?interface=configuration&addroom=<b>objname</b>&setfriendlynames=<b>friendlynames</b>&hiddenroom=<b>hiddenroom</b>&password=<b>password</b></code>

| Parameter     | Description   |Type |
| ------------- | ------------- |-----|
| objname       | Name of the room |String |
| friendlynames | Aliases of the name (separated by comma [,]) |String |
| hiddenroom    | Tells to the client if a room should be shown or hidden |Boolean |
| Password      | Server's password |String |

### Remove a room
<code><b>server-ip</b>:<b>port</b>/api?interface=configuration&removeroom=<b>objname</b>&password=<b>password</b></code>

| Parameter     | Description   |Type |
| ------------- | ------------- |-----|
| objname       | Name of the room to remove |String |
| Password      | Server's password |String |

### Add a new RGB light
<code><b>server-ip</b>:<b>port</b>/api?interface=configuration&addlightrgb=<b>objname</b>&setfriendlynames=<b>friendlynames</b>&description=<b>description</b>&addpinr=<b>Pin R</b>&addping=<b>Pin G</b>&addpinb=<b>Pin B</b>&client=<b>raspi-client</b>&room=<b>room</b>&password=<b>password</b></code>

| Parameter     | Description   |Type |
| ------------- | ------------- |-----|
| objname       | Name of the light |String |
| friendlynames | Aliases of the name (separated by comma [,]) |String |
| description   | What the device is / does (shown in json) |String |
| Pin R | RGB R GPIO pin |Unsigned Int32 |
| Pin G | RGB G GPIO pin |Unsigned Int32 |
| Pin B | RGB B GPIO pin |Unsigned Int32 |
| raspi-client | Name of the Raspi-Client |String |
| room | Name of the room |String |
| Password      | Server's password |String |

### Add a new W light
<code><b>server-ip</b>:<b>port</b>/api?interface=configuration&addlightw=<b>objname</b>&setfriendlynames=<b>friendlynames</b>&description=<b>description</b>&addpin=<b>pin</b>&client=<b>raspi-client</b>&room=<b>room</b>&password=<b>password</b></code>

| Parameter     | Description   |Type |
| ------------- | ------------- |-----|
| objname       | Name of the light |String |
| friendlynames | Aliases of the name (separated by comma [,]) |String |
| description   | What the device is / does (shown in json) |String |
| pin | GPIO pin |Unsigned Int32 |
| raspi-client | Name of the Raspi-Client |String |
| room | Name of the room |String |
| Password      | Server's password |String |

### Add a new relay
<code><b>server-ip</b>:<b>port</b>/api?interface=configuration&addrelay=<b>objname</b>&setfriendlynames=<b>friendlynames</b>&description=<b>description</b>&addpin=<b>pin</b>&client=<b>raspi-client</b>&room=<b>room</b>&password=<b>password</b></code>

| Parameter     | Description   |Type |
| ------------- | ------------- |-----|
| objname       | Name of the relay |String |
| friendlynames | Aliases of the name (separated by comma [,]) |String |
| description   | What the device is / does (shown in json) |String |
| pin | GPIO pin |Unsigned Int32 |
| raspi-client | Name of the Raspi-Client |String |
| room | Name of the room |String |
| Password      | Server's password |String |

### Add a new web relay
<code><b>server-ip</b>:<b>port</b>/api?interface=configuration&addwebrelay=<b>objname</b>&id=<b>id</b>&setfriendlynames=<b>friendlynames</b>&description=<b>description</b>&room=<b>room</b>&createbutton=<b>button type</b>&password=<b>password</b></code>

| Parameter     | Description   |Type |
| ------------- | ------------- |-----|
| objname       | Name of the relay |String |
| id | ID of the web relay (so you can change objname without flashing the code again) |String |
| friendlynames | Aliases of the name (separated by comma [,]) |String |
| description   | What the device is / does (shown in json) |String |
| room | Name of the room |String |
| button type | Add also a remote button linked to the web relay (it can be "none", "button" or "switch_buitton") |String|
| Password      | Server's password |String |


### Add a new button
<code><b>server-ip</b>:<b>port</b>/api?interface=configuration&addbutton=<b>objname</b>&addpin=<b>pin</b>&room=<b>room</b>&client=<b>raspi-client</b>&remote=<b>remote button</b>&password=<b>password</b></code>

| Parameter     | Description   |Type |
| ------------- | ------------- |-----|
| objname       | Name of the button |String |
| pin | GPIO pin (if it's a remote button don't put this parameter) |Unsigned Int32 |
| room | Name of the room |String |
| remote button | Is the button on a Raspi-Client's GPIO or remote (like web relay) |Boolean |
| raspi-client | Name of the Raspi-Client (must be "local" if remote button is true) |String |
| Password      | Server's password |String |

### Add a device to a button
<code><b>server-ip</b>:<b>port</b>/api?interface=configuration&buttonaddobject=<b>objname</b>&object=<b>device name</b>&password=<b>password</b></code>

| Parameter     | Description   |Type |
| ------------- | ------------- |-----|
| objname       | Name of the button |String |
| device name | Name of the switchable device to add | String |
| Password      | Server's password |String |

### Add an API command to a button
<code><b>server-ip</b>:<b>port</b>/api?interface=configuration&buttonaddcommand=<b>objname</b>&command=<b>command</b>&password=<b>password</b></code>

Remember that you can put "%EmulatedSwitchStatus%" on the command, it will be replaced with "true" and "false" alternately.

| Parameter     | Description   |Type |
| ------------- | ------------- |-----|
| objname       | Name of the button |String |
| command | API command to add | String |
| Password      | Server's password |String |


### Add a new switch button
<code><b>server-ip</b>:<b>port</b>/api?interface=configuration&addswitchbutton=<b>objname</b>&addpin=<b>pin</b>&room=<b>room</b>&client=<b>raspi-client</b>&remote=<b>remote button</b>&password=<b>password</b></code>

| Parameter     | Description   |Type |
| ------------- | ------------- |-----|
| objname       | Name of the switch button |String |
| pin | GPIO pin (if it's a remote button don't put this parameter) |Unsigned Int32 |
| room | Name of the room |String |
| remote button | Is the button on a Raspi-Client's GPIO or remote (like web relay) |Boolean |
| raspi-client | Name of the Raspi-Client (must be "local" if remote button is true) |String |
| Password      | Server's password |String |

### Add a device to a switch button
<code><b>server-ip</b>:<b>port</b>/api?interface=configuration&switchbuttonaddobject=<b>objname</b>&object=<b>device name</b>&password=<b>password</b></code>

| Parameter     | Description   |Type |
| ------------- | ------------- |-----|
| objname       | Name of the switch button |String |
| device name | Name of the switchable device to add | String |
| Password      | Server's password |String |

### Add an API command to a switch button
<code><b>server-ip</b>:<b>port</b>/api?interface=configuration&switchbuttonaddcommand=<b>objname</b>&command=<b>command</b>&type=<b>type</b>&password=<b>password</b></code>

| Parameter     | Description   |Type |
| ------------- | ------------- |-----|
| objname       | Name of the button |String |
| command | API command to add | String |
| type | Execute the command on switch on (put "on") or on switch off (put "off") | String |
| Password      | Server's password |String |

### Remove a device
<code><b>server-ip</b>:<b>port</b>/api?interface=configuration&removeobject=<b>objname</b>&password=<b>password</b></code>

| Parameter     | Description   |Type |
| ------------- | ------------- |-----|
| objname       | Name of the object to remove |String |
| Password      | Server's password |String |