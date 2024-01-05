We'll be using an ESP32 Microcontroller as the device that will grant Project Bilal access to network devices (Google / Sonos), and lives physically at the user's location while registered to the same network as the speakers intended to play the Athan.

**Why use ESP32 as opposed to Pico W (RP2040)?**
* Hard to find Pico W in bulk. The cheapest is $6 per board at low quantity. 
* Looks like we can get 50 ESP32 devices on AliExpress for $40 total.
* When we scale production at mass for this we will probably be dealing with a chip much similar to if not the ESP32 itself
* ESP32 is faster and there are some libraries that give us trouble still with the Pico 

### Responsibilities

* Reporting Status of Device / Network
* Playing audio files on the google network speakers
* Changing Volume of Speaker/s

### Onboarding

The user must first onboard the ESP32 device to the same local network as their smart speakers in order for it to perform the aforementioned responsibilities. We had to decide between WiFi and Bluetooth to perform this process each with its pros and cons.

##### WiFi
Make the device a WiFi access point so that the user connects to its WiFi. Then they follow prompts on a web page hosted by the device to specify their WiFi credentials which get written to the device. Once done the WiFi access point is shut off and the device always recognizes the home network. The downside here is that the user potentially needs to leave the app on their phone and connect to the access point creating UX friction. However this is quite easy to implement and the device can host the UI for setting up the network credentials.

[Here are some old notes of trying to use WiFi](https://github.com/Project-Bilal/.github/wiki/Lessons-Learned#wifi-onboarding-process)

##### Bluetooth
The alternative is to use low-level Bluetooth. The ESP32 device can omit a Bluetooth signal that the device can connect to. This can happen natively in the app and once the Bluetooth relationship is established the app on the phone can pass along WiFI credentials the ESP32 can use there on. The pro here is that the in app experience for the user should be very seamless

In both cases once WiFI credentials are passed to the ESP32 device it will not advertise BLE or WiFI unless it can no longer connect.

##### Device Registration flow

At a high level this is how the flow works:

1. ESP32 is plugged in to power on and advertises BLE since it is not able to connect to local network.
2. User opens up Project Bilal app on their mobile device that automatically recognizes the ESP32 based on UUID advertised _(see below)_.
3. The user in the mobile app specifies the WiFi connection information that is passed back to the ESP32 via BLE
4. The ESP32 stores this information and connects, going forward it will not advertise BLE unless it cannot connect.
5. The mobile app passes along the UUID information to AWS under the user's account to register the device and establish an MQTT topic for that device where future communication and commands will take place.

_Each ESP32 has a unique id (MAC). When the phone app connects to the ESP32 via bluetooth it is looking for a particular UUID that includes the MAC and an identifier._

### MQTT Communication
All communication with the the device is initiated by the cloud.  The device will never initiate a message to the broker, only callback to mqtt messages that are received. The communication with the device is all **time sensitive**.  The mqtt broker should set a ttl (time to live) on messages to auto expire after a certain time if the message is not successfully received.  This is important in case of stale messages that are sent while the device may have been turned off, or lost network connection. (Could cause device to play Athans that have been queued up previously)

**Registered MQTT Commands**
| Command  | Description |
| ------------- | ------------- |
| `play`  | Play audio provided by user  |
| `setVol`  | Set Volume of Device (Must be 3 characters, like 0.4) | 
| `status`  | Request device status.  Return status (enum) one of: `None`, `Connected`  |
| `reboot`  | Soft reboot of device  |
| `reset`  | Factory reset device  |

### OTA Updates
