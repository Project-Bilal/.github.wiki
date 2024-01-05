## References

Old docs and sites

- [Link to old Backlog](https://trello.com/b/BHtURwAd/fullstack)
- [Original brainstorming doc](https://docs.google.com/document/d/15pIAj9tXyEhCzW9Vbl2F_SZQwYg7CyIqy3obr4KGlvc/edit)
- [Old microcontroller doc](https://docs.google.com/document/d/1i6V_0X7Eg-1X6l9PClVD-AhO147w2ncWwDb1xNI4U6s/edit#)
- [Pi image](https://drive.google.com/file/d/19ubEPpZGOxZk_-FvAbLJX6qpDgqnZgh1/view?usp=share_link)
- [How to install manually on pi](https://docs.google.com/document/d/19OCriQ7RcWNi0dteq-AXgDtFewKo98qDYCD90DN1rA0/edit?usp=share_link)
- [Google Home Styling Folder](https://drive.google.com/drive/u/0/folders/10LCtBMDc6mYGKUpyX6A1ao0CDsP4wolP)

## Program the ESP32

Step by step instructions to get started with MicroPython on the ESP32 using Visual Studio Code. Note that is specific to the ESP32 and some things on the Pico W will be different. These are old instructions and there should be updated steps in the existing docs for the latest architecture.


### Get Started with VSC

First install some tools on your local machine

```python
pip3 install esptool
pip3 install setuptools
```

Then download the latest bin release from [[here](https://micropython.org/download/esp32/)](https://micropython.org/download/esp32/)

Plug in the device to your machine and make sure no other software is using it like another IDE

This is the boot/flash button

![Screenshot 2023-04-10 at 10.33.16.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/e05dcf62-da07-4891-a493-39ba621e0537/Screenshot_2023-04-10_at_10.33.16.png)

Run the command below, when you see the loading dots on screen hold the boot/flash button until the script proceeds to the next step then you can let go.

```bash
python3 -m esptool --chip esp32 erase_flash
```

Then install micropython using the bin you downloaded. Same thing with the boot/flash button

```bash
python3 -m esptool --chip esp32 write_flash -z 0x1000 esp32-20220618-v1.19.1.bin
```

Make sure [[Node js is installed](https://nodejs.org/en/download/)](https://nodejs.org/en/download/) on your machine

Install Pymakr in VSC (the newer version, which at the this time has less downloads)

In the left pane of VSC open up Pymaker, then in the bottom left pane you should see the device Next to the device should a terminal icon that will allow you test out some commands on it

## Create a project

In the explorer tab on the left hand pane you should see a place under PYMAKR to create a new project. Click the plus sign to create a new project and follow the prompts to name accordingly. You can choose a blank template or the LED template.

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/b611fee9-c18b-4d4b-ab71-0841834c5f44/Untitled.png)

Alternatively you can create your own directory for a project and open up the workspace. Either way once a project is created make sure to connect the device to that project. Click Add devices

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/bb1483a9-4bd7-467c-8846-0f573e0ab468/Untitled.png)

Then select the device from the checklist and click ok. Once connected it should like this.

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/08eb734c-8f2a-4063-a931-f123abf55432/Untitled.png)

## Hello World

Now let’s create a basic program and understand the file structure. The main two files are:

`boot.py` - This runs first and can be used to initialize things like wifi and RTC

`main.py` - this is the main entry point into our program and runs second

Here is an example `boot.py` file that connects to wifi

```python
# boot.py -- run on boot-up
import network
import ntptime
import machine

# Connect to Wi-Fi
ssid = "Franklin Street"
password = "fancy password"
wifi = network.WLAN(network.STA_IF)
wifi.active(True)
wifi.connect(ssid, password)
while not wifi.isconnected():
    pass

# Synchronize the RTC with an NTP server
ntptime.settime()

# Set the RTC to Pacific Standard Time
rtc = machine.RTC()
```

And here is a `main.py` file that flashes the LED light

```python
from machine import Pin
from time import sleep

led = Pin(2, Pin.OUT)

while True:
  led.value(not led.value())
  sleep(0.5)
```

Once you updated those files you can push them to the device. In the left pane, next to the device name is a cloud icon to sync the project to the device. 

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/c25acb5a-764a-48e1-a40c-2076211ef738/Untitled.png)

Once synced, you can hard reset the device to run the code. Hard reset is also next to the device name, by clicking on the ellipses and choosing hard reset device.

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/c5b48aa8-9433-41c2-8b7e-1f57339bc6c3/Untitled.png)

When you want it to stop click on Stop Script.

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/0b407227-0c03-4bd1-b311-14bf846d69ef/Untitled.png)

You can have the terminal open as well when a program is running to troubleshoot. There is a terminal icon next to the device name.

My recommendation is to always click on stop script before uploading any data to be safe. Sometimes you’ll have to restart VSC.

## Cast to Google

This is pretty easy. Make a new `lib` folder in your project workspace. Then create a new file in that folder `pichromecast.py`. Then the copy the code [[from here](https://github.com/GitHub30/pichromecast/blob/main/pichromecast.py)](https://github.com/GitHub30/pichromecast/blob/main/pichromecast.py) into the file so that we can use this package.

In your `[main.py](http://main.py)` file import the function like so `from lib.pichromecast import play_url`. Then you can play an audio file like so: `play_url('https://storage.googleapis.com/athans/takbir_1.mp3', '192.168.86.36')`

After you upload and reboot the device it should work. You need to know the IP of your Google device in order for this to work.

## Troubleshooting

- **Not able to see the device on the computer**. I wasn’t able to to connect it at all using my work computer obviously because it doesn’t allow external devices to connect to it. However I also had trouble with my personal computer, it was a bit finicky. The solution actually turned out to use a different perhaps shorter USB cable. I don’t know if certain cables might not work with it.
- **PYMAKR is spinning out trying to connect to the device.** Make sure there are no other VSC windows connected to the device. Sometimes disconnecting and reconnecting the device (clicking the button in PYMAKR) resolved the issue.
- Make for sure you don’t have another IDE connected to the device I keep making that mistake
- **Memory issue.** You can run out of memory quickly, you’ll see the error `OSError: [Errno 12] ENOMEM`. In that case you can just restart the machine. `machine.reset()`

## data.json

Here is an example `data.json` file that is used to store the configs on the pi in the old architecture. This is no longer relevant

```json
{
    "settings": {
        "lat": 47.123,
        "long": -120.123,
        "method": "ISNA",
        "jurisprudence": "Standard",
        "tz": "America/Los_Angeles",
        "athans": {
            "fajr": {
                "athanToggle": true,
                "icon": "mdi-weather-sunset-up",
                "name": "Fajr",
                "notificationTime": 10,
                "notificationToggle": true,
                "volume": 40,
                "athan": {
                    "label": "Fajr Athan 1",
                    "desc": "Mohammad Al-Amin Mosque Beirut",
                    "value": "athan_fajr_1.mp3",
                    "type": "fajr"
                },
                "notification": {
                    "label": "Tweet",
                    "value": "tweet.mp3",
                    "type": "notification"
                }
            },
            "dhuhr": {
                "athanToggle": true,
                "icon": "mdi-weather-sunny",
                "name": "Dhuhr",
                "notificationTime": 10,
                "notificationToggle": true,
                "volume": 40,
                "athan": {
                    "label": "Takbir 2",
                    "desc": "Alafasy Partial Athan",
                    "value": "takbir_2.mp3",
                    "type": "takbir"
                },
                "notification": {
                    "label": "Tweet",
                    "value": "tweet.mp3",
                    "type": "notification"
                }
            },
            "asr": {
                "athanToggle": true,
                "icon": "mdi-weather-partly-cloudy",
                "name": "Asr",
                "notificationTime": 10,
                "notificationToggle": true,
                "volume": 40,
                "athan": {
                    "label": "Takbir 3",
                    "desc": "Athkar App Partial Athan",
                    "value": "takbir_3.mp3",
                    "type": "takbir"
                },
                "notification": {
                    "label": "Tweet",
                    "value": "tweet.mp3",
                    "type": "notification"
                }
            },
            "maghrib": {
                "athanToggle": true,
                "icon": "mdi-weather-sunset-down",
                "name": "Maghrib",
                "notificationTime": 10,
                "notificationToggle": true,
                "volume": 40,
                "athan": {
                    "label": "Athan 5",
                    "desc": "Bosnia",
                    "value": "athan_5.mp3",
                    "type": "athan"
                },
                "notification": {
                    "label": "Tweet",
                    "value": "tweet.mp3",
                    "type": "notification"
                }
            },
            "isha": {
                "athanToggle": true,
                "icon": "mdi-weather-night",
                "name": "Isha",
                "notificationTime": 10,
                "notificationToggle": true,
                "volume": 40,
                "athan": {
                    "label": "Athan 3",
                    "desc": "Ameen Ka3sees Algeria",
                    "value": "athan_3.mp3",
                    "type": "athan"
                },
                "notification": {
                    "label": "Tweet",
                    "value": "tweet.mp3",
                    "type": "notification"
                }
            }
        },
        "speaker": {
            "cast_type": "audio",
            "port": 8009,
            "name": "Studio Display",
            "ip": "192.168.86.36",
            "uuid": "59591d9e-db4f-2fba-bb22-55d2a5b79298",
            "model": "Google Nest Hub"
        }
    }
```