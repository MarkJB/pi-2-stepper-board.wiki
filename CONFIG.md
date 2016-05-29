This explains how to setup the serial port to work with the GPIO pins.

Don't forget to put jumpers on Pins 1&2 and 3&4 on P6 (COM) otherwise the Arduino and Pi can't talk!

[[images/IMG_20160529_153908282.jpg]]

**Raspbian Jessie 2016-05-10**

Due to some changes in this distro, getting the 'fast' UART mapped back to GPIO 14 & 15 is a bit easier but it has been hit and miss in my testing. If this doesn't work, reimage and try again.

`sudo apt-get update && sudo apt-get -y upgrade`

Disable serial port log-in with raspi-config. 
`sudo raspi-config`
From the menu choose 'Advanced Options' then 'Serial' and choose 'No'

Edit /boot/config.txt with `sudo nano /boot/config.txt`, find and change `enable_uart=0` to `enable_uart=1`. Also add `dtoverlay=pi3-disable-bt`. Save and exit the file

Reboot your Raspberry Pi with `sudo reboot`

Download and extract the Arduino IDE for ARM from arduino.cc (the version installed by apt-get will not work).

Find and run the 'arduino' file. You can do this in a terminal window by navigating to the directory where you extracted the Arduino IDE, then as the pi user run `./arduino`. You can also launch it from the file explorer by double clicking the 'arduino' file. Alternativley you can install the IDE by running the install.sh script as root. The Arduino IDE will then be shown in the Programming menu.

The serial port in the IDE will be ttyAMA0.

You can use /dev/ttyAMA0 or /dev/serial0 as the target port in the vPiP config.

___

**Raspbian Jessie 2016-03-18 and earlier (maybe)**

First we need to disable the default settings (by default it is possible to log in to the Pi using a serial connection on the GPIO pins. These settings disable that feature.).

From a terminal window, run `sudo raspi-config`

From the menu choose 'Advanced Options' then 'Serial' and choose 'No'

Next we need to create a udev rules file to link the serial port with the port name that the Arduino will use.

From a terminal window, run `sudo nano /etc/udev/rules.d/80-vpip.rules` and paste the following text into the file.

```
KERNEL=="ttyAMA0", SYMLINK+="ttyS0",GROUP="dialout",MODE:=0666
KERNEL=="ttyACM0", SYMLINK+="ttyS1",GROUP="dialout",MODE:=0666
```

Save and exit.

Reboot the Pi.

You can now use /dev/ttyS0 for the Arduino IDE and for vPiP.

___

**Uploading the firmware**

At this point the serial port should be working and you can update the firmware directly from the Pi.

To do that we need the Arduino IDE. We can install it from a terminal window by running `sudo apt-get install arduino`

It should do its thing and create an 'Electronics' entry in the program menu, with Arduino in it. Run the Arduino IDE from there.

Select the board type (Tools->Board->Arduino Pro or Pro Mini (3.3v, 8MHz) w/ ATmega328).

Select the serial port appropriate to the build of Raspbian you are running.

Open the 'Blink' example (File->Examples->Basics->Blink)

Now try uploading that to the Arduino to make sure everything is working (I like to edit the default values to create a distinct flashing pattern so I know it worked as most of the Arduinos I have tried usually have the blink program installed by the factory). 

Note: Flashing the firmware requires you to manually reset the Arduino (push the reset button) as soon as the IDE says uploading.

To upload the vPiP firmware first we need a copy of the vPiP repository.

In a terminal window run `git clone https://github.com/brianinnes/vPiP.git`

From the Arduino IDE, do 'File->Open'. Navigate to ../vPiP/Arduino/StepperDriver and open StepperDriver.ino.

Edit any of the settings as needed (see the vPiP wiki for details).

Upload the firmware to the Arduino and you should be ready to run vPiP!

Note: There is also an issue with vPiP not starting comms correctly as it is expecting the Arduino to reset as soon as a serial connection is established but that doesn't happen with the Pro Mini. You can get things running by pressing the reset button on the Pro Mini. I've found that running vPiP and waiting 10secs before resetting the Arduino seems pretty reliable.
