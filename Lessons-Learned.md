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

I haven’t touched C since 2013 and working with MicroPython we can get going much faster for now. We may have to come back to this later on as we scale.

**Use ESP-IDF we switch back to C**

Coming back here to note that we should actually look at using ESP-IDF in VSC and NOT Arduino. It's better for production level IoT device. Don't use Platform IO either

### WiFi onboarding process

We are likely sticking with BLE for device onboarding but we did attempt to use WiFI early on and here are some notes about it.

- [[This is a WiFi manager in C](https://dronebotworkshop.com/wifimanager/)](https://dronebotworkshop.com/wifimanager/)
    - This seems ideal if we are using C
    - resetsettings() method is good for testing to clear our username/pass
    - I have to figure out if I should use it or modify it. Do I need to download the full source code and have it live in the project? Otherwise I should just come up with my own version that is a lot simpler.
    - Write requirements for a simplified more user friendly version of this.
- [[A more complex WiFi manager](https://github.com/khoih-prog/WiFiManager_Generic_Lite)](https://github.com/khoih-prog/WiFiManager_Generic_Lite) in C that I didn’t try
- [[Here is one](https://randomnerdtutorials.com/micropython-wi-fi-manager-esp32-esp8266/)](https://randomnerdtutorials.com/micropython-wi-fi-manager-esp32-esp8266/) that I had trouble with for the pico but I think it worked for the ESP32 (micropython). I made some mods so it could work on the pico.
    - Any references to LED in main were updated to work with Pico.
    - Create a blank “wifi.dat” file in the pico so the code can read/write from it.
    - Remove the “else: open” logic that automatically connects to an open wifi network if there is one. That would suck if it connects to some random network and just sticks to it.
    - Look into breaking the loop when it connects to a wifi from the “wifi.dat” file instead of looping through each one
    - Remove the authmode “parameter” references as that doesn’t work with the pico. Just delete the parameter altogether. I also deleted the “channel” references
    - I think the issue with this is that in the “start” function the “.active” step should come after the “config” step. Also there should be a while function until it’s truly active.
- [[A much simple WiFi manager](https://github.com/ferreira-igor/micropython-wifi_manager)](https://github.com/ferreira-igor/micropython-wifi_manager) using micropython that has a not so great UI but I think I got it to work. Take a look at what mods I did for the other WiFi manager and additionally consider these:
    - When I chose my wifi network “Franklin Street” it was replacing the space with a “+”, probably due to the regex. So I added this line of code ssid = ssid.replace('+',' ') in the “__HandleConfigure” function right after the first “ssid” reference.
    - Make sure to plug and replug the pico for the access point changes to take effect
    - The UI on this is pretty crappy. I would prefer to use the one above if I can get it to work
