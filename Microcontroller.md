Micro-controller is the device that will grant Project Bilal access to network devices (Google / Sonos), and lives physically at the user's location while registered to the same network as the speakers intended to play the Athan. 


### Responsibilities

* Reporting Status of Device / Network
* Playing audio files on the google network speakers
* Changing Volume of Speaker/s

### Onboarding

##### Wi-Fi Onboarding
Process to get the device onto the users Wi-Fi network using WAP. WAP is a wi-fi feature that allows the device to cast it's own private or public network, and serve a dedicated page to have the user enter the credentials to the device.  The device then stores the credentials, reboots and logs onto the users wifi.  


##### Device Registration

Each device has a unique id. Using `pico_get_unique_board_id()` we can grab this from the board and propagate it to the phone app.  The app will then call AWS lambda function to create an mqtt broker with the associated user/device, so that the commands can be read and received using this device id. 




### MQTT Communication
All communication with the the device is initiated by the cloud.  The device will never initiate a message to the broker, only callback to mqtt messages that are received. The communication with the device is all **time sensitive**.  The mqtt broker should set a ttl (time to live) on messages to auto expire after a certain time if the message is not successfully received.  This is important in case of stale messages that are sent while the device may have been turned off, or lost network connection. (Could cause device to play Athans that have been queued up previously)

**Registered MQTT Commands**
| Command  | Description |
| ------------- | ------------- |
| `play`  | Play audio provided by user  |
| `status`  | Request device status.  Return status (enum) one of: `None`, `Connected`  |
| `reboot`  | Soft reboot of device  |
| `reset`  | Factory reset device  |



 ##### OTA Updates


Testing markdown highlighted notes:

> [!NOTE]
> Highlights information that users should take into account, even when skimming.

> [!TIP]
> Optional information to help a user be more successful.

> [!IMPORTANT]
> Crucial information necessary for users to succeed.

> [!WARNING]
> Critical content demanding immediate user attention due to potential risks.

> [!CAUTION]
> Negative potential consequences of an action.