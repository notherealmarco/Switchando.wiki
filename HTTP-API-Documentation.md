# HomeAutomation 4.5 HTTP API

HomeAutomation's API provides you full control to HomeAutomation Server.
With this API you can create your own client with your own UI to control HomeAutomation.

# How it works

This API is based on HTTP/GET requests, every request is following this format: <code><b>https</b>://<b>server-ip</b>:<b>port</b>/api?interface=<b>{sub API and methods}</b></code>

The protocol by default is HTTP, read the _how to create an SSL certificate_ page.

*This API is organized in different sub APIs (or modules), every module has got his own methods (you can learn more about the structure by visiting the _work in progress_ page).

# Index

These are all the modules's API

* [Get data API](HTTP-API-Documentation#get-data-api)
* RGB Lights API
* W (PWM single channel) Lights API
* Relays API
* Buttons API (for remote buttons only, please look at the _remoterelay_ page)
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

Room json data:

| Parameter     | Description   |Type |
| ------------- | ------------- |-----|
| Name          | Name of the room    |String |
| FriendlyNames | Aliases of the name |Sting[] |
| Objects       | Devices in the room (see the next paragraph) |IObject[] |
| Hidden        | Tells to the client if a room should be shown |Boolean |

### Get devices
<code><b>server-ip</b>:<b>port</b>/api?get=devices&password=<b>password</b></code>

IObject json data:

| Parameter     | Description   |Type |
| ------------- | ------------- |-----|
| Name          | Name of the device  |String |
| FriendlyNames | Aliases of the name |Sting[] |
| Description   | What the devices is/do in real life |String |
| ObjectType    | What device is (e.g. an RGB light or a relay) |Integer |

Remember that every device has got his own properties, thease are the properties that every device has got.

### Get switchable devices
<code><b>server-ip</b>:<b>port</b>/api?get=switchabledevices&password=<b>password</b></code>

ISwitchableObject json data:

| Parameter     | Description   |Type |
| ------------- | ------------- |-----|
| Name          | Name of the device  |String |
| FriendlyNames | Aliases of the name |Sting[] |
| Description   | What the devices is/do in real life |String |
| Switch        | Is the device on or off? |Boolean |
| ObjectType    | What device is (e.g. an RGB light or a relay) |Integer |

Remember that every device has got his own properties, thease are the properties that every device has got, and a ISwitchableObject can be parsed into an IObject.

### Get Raspi-Clients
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
| FriendlyNames | Aliases of the name |Sting[] |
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
* Change RGB color
* Set on / off
* Dimm the light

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
| FriendlyNames | Aliases of the name |Sting[] |
| Description   | What the devices is/do in real life |String |
| Switch        | Is the device on or off? |Boolean |
| ObjectType    | What device is (e.g. a light or a relay) (lights are 0) |Integer |
| LightType     | What light is (ObjectType is the same for all the lights) (W lights are 1) |Integer |
| Pin           | GPIO pin    |Unsigned Int32 |
| Value         | PWM value (brightness from 0 to 255)   |Unsigned Int32 |
| Brightness    | % of brightness (returns 100% on every value change) |Unsigned Int32 |
| ClientName    | Raspi-Client's name |String |

### API methods
* Change brightness (PWM duty-cycle)
* Set on / off
* Dimm the light (useless, works like RGB's one)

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
This API allows you to switch on and off a relay

### JSON structure

| Parameter     | Description   |Type |
| ------------- | ------------- |-----|
| Name          | Name of the device  |String |
| FriendlyNames | Aliases of the name |Sting[] |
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
* Click a button
* Switch (on / off) a switch button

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

# WORK IN PROGRESS