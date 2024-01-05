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

Then download the latest bin release from [here](https://micropython.org/download/esp32/)

Plug in the device to your machine and make sure no other software is using it like another IDE

This is the boot/flash button

![](https://github.com/Project-Bilal/.github/blob/main/ESP32.png)

Run the command below, when you see the loading dots on screen hold the boot/flash button until the script proceeds to the next step then you can let go.

```bash
python3 -m esptool --chip esp32 erase_flash
```

Then install micropython using the bin you downloaded. Same thing with the boot/flash button

```bash
python3 -m esptool --chip esp32 write_flash -z 0x1000 esp32-20220618-v1.19.1.bin
```

Make sure [Node js is installed](https://nodejs.org/en/download/) on your machine

Install Pymakr in VSC (the newer version, which at the this time has less downloads)

In the left pane of VSC open up Pymaker, then in the bottom left pane you should see the device Next to the device should a terminal icon that will allow you test out some commands on it

### Create a project

In the explorer tab on the left hand pane you should see a place under PYMAKR to create a new project. Click the plus sign to create a new project and follow the prompts to name accordingly. You can choose a blank template or the LED template.

Alternatively you can create your own directory for a project and open up the workspace. Either way once a project is created make sure to connect the device to that project. Click Add devices

Then select the device from the checklist and click ok.

### Hello World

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

Once synced, you can hard reset the device to run the code. Hard reset is also next to the device name, by clicking on the ellipses and choosing hard reset device.

When you want it to stop click on Stop Script.

You can have the terminal open as well when a program is running to troubleshoot. There is a terminal icon next to the device name.

My recommendation is to always click on stop script before uploading any data to be safe. Sometimes you’ll have to restart VSC.

### Cast to Google

This is pretty easy. Make a new `lib` folder in your project workspace. Then create a new file in that folder `pichromecast.py`. Then the copy the code [from here](https://github.com/GitHub30/pichromecast/blob/main/pichromecast.py) into the file so that we can use this package.

In your `main.py` file import the function like so `from lib.pichromecast import play_url`. Then you can play an audio file like so: `play_url('https://storage.googleapis.com/athans/takbir_1.mp3', '192.168.86.36')`

After you upload and reboot the device it should work. You need to know the IP of your Google device in order for this to work.

### Troubleshooting

- **Not able to see the device on the computer**. I wasn’t able to to connect it at all using my work computer obviously because it doesn’t allow external devices to connect to it. However I also had trouble with my personal computer, it was a bit finicky. The solution actually turned out to use a different perhaps shorter USB cable. I don’t know if certain cables might not work with it.
- **PYMAKR is spinning out trying to connect to the device.** Make sure there are no other VSC windows connected to the device. Sometimes disconnecting and reconnecting the device (clicking the button in PYMAKR) resolved the issue.
- Make for sure you don’t have another IDE connected to the device I keep making that mistake
- **Memory issue.** You can run out of memory quickly, you’ll see the error `OSError: [Errno 12] ENOMEM`. In that case you can just restart the machine. `machine.reset()`

## Orange Pi Zero 2W

Follow this guide to set up an [Orange Pi Zero 2W](http://www.orangepi.org/html/hardWare/computerAndMicrocontrollers/details/Orange-Pi-Zero-2W.html) with the Project Bilal backend. We are currently piloting this process as prototype to get some alpha users. It’s an alternative to using the microcontroller in the short term which requires more complex architecture.

### Flash microSD card

First we’ll have to flash an OS onto a microSD card. A common issue is using an SD card that is not up to par. When in doubt get a high quality an A1 SanDisk. Armbian recommends only using an A1 card. My cheap 8GB actually failed.

The Orange Pi supports a variety of operating systems. I’m going to be using a CLI flavor of Armbian. The only image that worked for me was downloading it off of the OrangePi website. Find the device and go to the [downloads page](http://www.orangepi.org/html/hardWare/computerAndMicrocontrollers/service-and-support/Orange-Pi-Zero-2W.html). 

Scroll down and click on the Debian downloads. I went into the Linux 6.1 Kernel folder and then into the 1GB_2GB memory version. Looking at my Ali Express order my board is 1GB.

I specifically downloaded the Bookworm Server version. Since it’s a 7z file I extracted it to get the actual image file.

Then we’ll use [balenaEtcher](https://etcher.balena.io/) to write the OS to the card. (Optional) format the card before the flash process using [this tool](https://www.sdcard.org/downloads/formatter/) .

### Booting up

Power up the board, make sure you have the following plugged in:

- Keyboard via USB-C
- miniHDMI connected to monitor
- power via USB-C
- Flashed microSD card

I had some trouble with the keyboard initially. What ended up working for me is to swap the power and keyboard usb-c ports on the board. Also make sure you have everything plugged in before connecting the power.

### Setting up Headless

First thing connect to WiFi. use this command `nmtui-connect` and follow the steps on screen.

**Then we’ll update the system:**

`sudo apt update`

`sudo apt upgrade`

**Then we’ll update the hostname:**

`hostnamectl set-hostname project-bilal-orange`

I’m going to use that hostname for consistency, we can figure this out later

After setting the hostname you’ll need to reboot

`sudo reboot`

After the reboot we have to restart the ssh service

`sudo service ssh restart`

Now we’ll be able to ssh from our computer in the terminal

`ssh orangepi@project-bilal-orange`

the password is `orangepi`

### Install dependencies

First we need to install pipenv `sudo apt install pipenv`

Then make sure you’re in the home folder and download the code

`git clone https://github.com/Project-Bilal/bilal-backend.git`

Go into the folder and install the dependencies `pipenv install --ignore-pipfile`

To test it out `pipenv run python app.py`

You can also activate the shell for the environment and run it

`pipenv shell` then `python app.py` when done to exit the shell `exit`

### Setup the service

We need to setup the service that runs on startup on the pi and keeps running in the backgrond

Create the file: `sudo vi /etc/systemd/system/bilal.service`

**The contents of the file**

```bash
[Unit]
Description=Bilal Service
After=multi-user.target

[Service]
Type=idle
User=orangepi
Restart=always
WorkingDirectory=/home/orangepi/bilal-backend
ExecStart=/usr/bin/pipenv run python app.py

[Install]
WantedBy=multi-user.target
```

**Run these commands to set it up and start it**

`sudo systemctl daemon-reload`

`sudo systemctl enable bilal.service`

`sudo systemctl start bilal.service`

And then you can check the status of the service

`sudo systemctl status bilal.service`

### Setup Wifi Connect

_Note that I didn't get this section of code to work because I wasn't able to get the WiFi connect to work._

This is so that when the device doesn’t connect to a wifi network we can establish a connection. Use your phone to connect to the wifi the pi broadcasts and setup the wifi connection.

Navigate to the home folder `cd ~`

Run the install script `bash <(curl -L https://github.com/balena-io/wifi-connect/raw/master/scripts/raspbian-install.sh)`

I got an error running this but didn’t impact the service at the end

Copy the startup script `curl https://raw.githubusercontent.com/Project-Bilal/bilal-backend/80dea6ce33ef122e88859c7b955a2da9cb5ef5b4/bilal_backend/scripts/start-wifi-connect.sh > start-wifi-connect.sh`

Make the file executable `chmod +x start-wifi-connect.sh`

Create a startup service `sudo vi /lib/systemd/system/wifi-connect-start.service`. Update paths as needed.

```
[Unit]
Description=Balena wifi connect service
After=NetworkManager.service

[Service]
Type=simple
ExecStart=/home/orangepi/start-wifi-connect.sh
Restart=on-failure
StandardOutput=syslog
SyslogIdentifier=wifi-connect
Type=idle
User=root

[Install]
WantedBy=multi-user.target

```

Enable the service `sudo systemctl enable wifi-connect-start.service`

Reboot `sudo reboot`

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