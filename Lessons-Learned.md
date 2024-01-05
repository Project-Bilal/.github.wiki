### ESP32  >  Pi Pico W

- The Pico W is more expensive than a Chinese ESP32
- It is the industry standard if we want to scale
- If we want to get something manufactured custom for us it will have to be the EPS32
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
Additionally getting the UUID is different. If we were to accomodate for both we need to keep the code in mind.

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

We can revisit this later but Go doesn’t have as much support when troubleshooting including not so great libraries for WiFi and bluetooth. Although it is more efficient than MicroPython we would prioritize C over it most likley.

### C has a steep learning curve

**Use ESP-IDF we switch back to C**

Coming back here to note that we should actually look at using ESP-IDF in VSC and NOT Arduino. It's better for production level IoT device. Don't use Platform IO either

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

