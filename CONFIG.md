This explains how to setup the serial port to work with the GPIO pins.

**tl;dr**

1. Jumper pins 1&2 & 3&4 on JP6 (COM)
2. Disable serial with raspi-config
3. Create `/etc/udev/rules.d/80-vpip.rules` with the following content:
   
   KERNEL=="ttyAMA0", SYMLINK+="ttyS0",GROUP="dialout",MODE:=0666  
   KERNEL=="ttyACM0", SYMLINK+="ttyS1",GROUP="dialout",MODE:=0666  
4. Reboot
5. Use `/dev/ttyS0`

**end of tl;dr**

Put jumpers on Pins 1&2 and 3&4 on P6 (COM) otherwise the Arduino and Pi can't talk!

These instructions are for Raspbian Jessie.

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

At this point the serial port should be working and you can update the firmware directly from the Pi.

To do that we need the Arduino IDE. We can install it from a terminal window by running `sudo apt-get install arduino`

It should do its thing and create an 'Electronics' entry in the program menu, with Arduino in it. Run the Arduino IDE from there.

Select the board type (Tools->Board->Arduino Pro or Pro Mini (3.3v, 8MHz) w/ ATmega328).

Select the serial port (Tools->Serial Port->/dev/ttyS0). Note: You may have to tell vPiP to use /dev/ttyS0 as well.

Open the 'Blink' example (File->Examples->Basics->Blink)

Now try uploading that to the Arduino to make sure everything is working (I like to edit the default values to create a distinct flashing pattern so I know it worked as most of the Arduinos I have tried usually have the blink program installed by the factory). 

Note: Flashing the firmware requires you to manually reset the Arduino (push the reset button) as soon as the IDE says uploading.

To upload the vPiP firmware first we need a copy of the vPiP repository.

In a terminal window run `git clone https://github.com/brianinnes/vPiP.git`

From the Arduino IDE, do 'File->Open'. Navigate to ../vPiP/Arduino/StepperDriver and open StepperDriver.ino.

Edit any of the settings as needed (see the vPiP wiki for details).

Upload the firmware to the Arduino and you should be ready to run vPiP!

Note: There is also an issue with vPiP not starting comms correctly as it is expecting the Arduino to reset as soon as a serial connection is established but that doesn't happen with the Pro Mini. You can get things running by pressing the reset button on the Pro Mini. I've found that running vPiP and waiting 10secs before resetting the Arduino seems pretty reliable.
