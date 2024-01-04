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
| `setVol`  | Set Volume of Device (Must be 3 characters, like 0.4) | 
| `status`  | Request device status.  Return status (enum) one of: `None`, `Connected`  |
| `reboot`  | Soft reboot of device  |
| `reset`  | Factory reset device  |


Things that we tried that didn’t turn out great

### ESP32  >  Pi Pico W

- The Pico W is more expensive than a Chinese ESP32
- At the time of writing we can’t change the hostname of it easily or at all
- Most libraries and resources are much better suited for the ESP32
- It involves more steps to get started
- Several Wifi Managers we found don’t work out of the box with the Pico

**Some things to note about interfacing with the Pico that are different**

For example interacting with the LED

```python
import machine
led = machine.Pin("LED", machine.Pin.OUT)
led.toggle()
```

The WiFi managers had their own differences, read more about in the [[WiFi manager section](https://www.notion.so/Decisions-fe2071fdf6504d9489e844fe104d08ab?pvs=21)](https://www.notion.so/Decisions-fe2071fdf6504d9489e844fe104d08ab?pvs=21)

********************************************************************************************************************************************Here are some tips on getting started with the Pico if we came back to it********************************************************************************************************************************************

To get started with the pico, hold down the button and plug into the computer. It will show up as a drive. On the latest MacOS there is an error with dealing with it in finder so instead use the terminal. First make sure you download the latest [[UF2 file](https://rpf.io/pico-w-firmware)](https://rpf.io/pico-w-firmware). Then copy it to the pico.

`cp -X somefile.uf2 /Volumes/RPI-RP2/`

Alternatively you can use [[Thonny](https://thonny.org/)](https://thonny.org/) to do all this stuff. You still need to attach the pico as a drive, but then in Thonny in the bottom right you can click on the menu to write the latest micropython UF2 from the web directly onto the pico. If you already have the firmware on the pico and want to use Thonny just toggle to it in the bottom right.

In Thonny you can also manage packages by going to tools. Good packages to install are “picozero” and “pichromecast” and “micropython-phew”

Thonny also lets you open up files directly from the pico and edit them using the standard open files button. When you save or open a file you can always choose to do it from PC or Pico. Note that when you make edits to a file on pico and save it will likely restart the pico.

To install packages manually see [[this pdf](https://datasheets.raspberrypi.com/picow/connecting-to-the-internet-with-pico-w.pdf)](https://datasheets.raspberrypi.com/picow/connecting-to-the-internet-with-pico-w.pdf)

Also at some point you might have to “nuke” the pico if you want to start from scratch. [[Download the nuke file here](https://drive.google.com/file/d/1wxy1eJGu5cVpCtDQGvWF3QrOBhoOmvvr/view?usp=share_link)](https://drive.google.com/file/d/1wxy1eJGu5cVpCtDQGvWF3QrOBhoOmvvr/view?usp=share_link).

`cp -X somefile.uf2 /Volumes/RPI-RP2/`

If you take the manual approach and want to use VScode then make sure the UF2 file is already on the pi and make a folder your work. In that folder in vsc go to “all commands” and find the “configured project” command under the pico go extension. Run that, then on the bottom there should be a button that shows vsc is connected to the device. You can’t connect both Thonny and vsc at the same time. There is a run button at the bottom that can run the current file on the pico. You can also use the shell at the bottom. There are other commands you can use to upload the full library or certain files to the pico. Thonny has an easier to use file upload system. You can see what files are on the pico by doing `os.listdir()`.

### Go is not as well supported

We can revisit this later ut Go doesn’t have as much support when troubleshooting

Here is what I did to get started

---

First update brew and install golang

`brew update&& brew install golang`

---

Add these to bash profile or rc

`export GOPATH=$HOME/go`

`export GOROOT="$(brew --prefix golang)/libexec"`

`export PATH="$PATH:${GOPATH}/bin:${GOROOT}/bin"`

---

Install tinygo

`brew tap tinygo-org/toolsbrew install tinygo`

---

[[Following this tutorial](https://medium.com/@wattanai.tha/go-tutorial-series-ep-1-building-rest-api-with-gin-7c17c7ab1d5b)](https://medium.com/@wattanai.tha/go-tutorial-series-ep-1-building-rest-api-with-gin-7c17c7ab1d5b)

Install go chromecast

`go install github.com/vishen/go-chromecast@latest`

### C has a steep learning curve

I haven’t touched C since 2013 and working with micropython we can get going much faster for now. We may have to come back to this later on as we scale. Here are some things to look at if we return to C:

- [[Here is a tutorial](https://randomnerdtutorials.com/esp32-ntp-timezones-daylight-saving/)](https://randomnerdtutorials.com/esp32-ntp-timezones-daylight-saving/) to check out on setting system time based on timezone
- [[Alarm library](https://github.com/PaulStoffregen/TimeAlarms.git)](https://github.com/PaulStoffregen/TimeAlarms.git) for scheduling things that extends the time library. The .git url was added to the .ini file to add this library. Here is the [[wiki page](https://www.pjrc.com/teensy/td_libs_TimeAlarms.html)](https://www.pjrc.com/teensy/td_libs_TimeAlarms.html) for it.
- Look into using the [[C++ library](http://praytimes.org/code/)](http://praytimes.org/code/) to locally calculate athan

**If you want to use VSC instead of Arduino when programming in C**

Install the extension PlatformIO, after restarting there is a home button in the bottom toolbar. Go there then Create a new project. I chose the board “Espressif ESP32 Dev Module”, but other boards like wroom work as well. Before all this make sure that the Espressif 32 is installed in the Platforms section of the PIO home page. Installing the wifimanager from libraries in PIO Home did not work. Instead include a line in the platform.ini file

`lib_deps = https://github.com/tzapu/WiFiManager.git`

Also add this line for forcing upload to the right port, you can find the right port in the devices section of PIO Home

`upload_port = /dev/cu.usbserial-0001`

Lastly add in the monitor speed config accordingly

`monitor_speed = 115200`

In the main.cpp file in order for wifimanager to work we need to add these at the top

```python
#include <Update.h>
#include <WebServer.h>
#include <DNSServer.h>
```

I had some trouble when uploading where I needed to plug/unplug the device. When uploading make sure to hit the button on the board when the dots appear just like in Arduino. One time I got an error when uploading that was resolved with closing VSC and reopening. It’s like I had to kill the connection to the port there.

### Revisit Arduino IDE if we switch back to C

I followed [[this tutorial](https://www.youtube.com/watch?v=b01l9O43t5Y)](https://www.youtube.com/watch?v=b01l9O43t5Y) and pieces of [[this one](https://www.youtube.com/watch?v=CD8VJl27n94&t=105s)](https://www.youtube.com/watch?v=CD8VJl27n94&t=105s), using this [[ESP32 board](https://www.amazon.com/gp/product/B0718T232Z/ref=ppx_yo_dt_b_asin_image_o01_s00?ie=UTF8&psc=1)](https://www.amazon.com/gp/product/B0718T232Z/ref=ppx_yo_dt_b_asin_image_o01_s00?ie=UTF8&psc=1).

Download the Arduino IDE, and then go to preferences and add this URL

[`https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json`](https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json)

You can find the updated URL by searching for the official documentation. But it shouldn’t change

Then go to Tools -> Board -> Board Manager and install ESP32.

Once installed go back to Tools -> Board -> ESP32 Arduino -> and select the ESP32 Dev Module board

Make sure the right port is selected, but plugging the arduino in and out it should be obvious which one

Select the board from the screen where you write code. Then run some basic code. A good one to run is under Files-> Examples -> ESP32 -> ChipId

Copy paste the code into your other screen and run push it to the board. I had an error unless I held down the right button while the three dots were showing up in the console that was showing the upload. In order to see the output, in the top right click on Serial Monitor. Watch the output, if gibberish then change the baud number to match the code.

 ##### OTA Updates
