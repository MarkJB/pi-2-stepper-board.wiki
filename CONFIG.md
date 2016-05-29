This explains how to setup the serial port to work with the GPIO pins.

Don't forget to put jumpers on Pins 1&2 and 3&4 on P6 (COM) otherwise the Arduino and Pi can't talk!

[[images/IMG_20160529_153908282.jpg]]

**Raspbian Jessie 2016-05-10**

Due to some changes in this distro, getting the 'fast' UART mapped back to GPIO 14 & 15 is a bit easier but it has been hit and miss in my testing. If this doesn't work, reimage and try again.

1) In a terminal window run `sudo apt-get update && sudo apt-get -y upgrade`

2) Then disable serial port log-in with raspi-config. 
Run `sudo raspi-config`
From the menu choose 'Advanced Options' then 'Serial' and choose 'No'

3) Edit /boot/config.txt with `sudo nano /boot/config.txt`, find and change `enable_uart=0` to `enable_uart=1`. Also add `dtoverlay=pi3-disable-bt` at the end of the file. Save and exit by pressing 'ctrl-x' followed by 'y'.

4) Reboot your Raspberry Pi with `sudo reboot`

5) When your Pi has rebooted, download and extract the Arduino IDE for ARM from arduino.cc (the version installed by apt-get will not work).

Find and run the 'arduino' file. You can do this in a terminal window by navigating to the directory where you extracted the Arduino IDE, then as the pi user run `./arduino`. You can also launch it from the file explorer by double clicking the 'arduino' file. 

Alternativley you can install the IDE by running the install.sh script as root with `sudo ./install.sh` from the extracted directory. The Arduino IDE shortcut will then be shown in the Programming menu and on the desktop.

The serial port in the IDE will be ttyAMA0.

You can use /dev/ttyAMA0 or /dev/serial0 as the target port in the vPiP config.

___


**Uploading the firmware**

At this point the serial port should be working and you can update the firmware directly from the Pi.

Run the IDE and select the board type (Tools->Board->"Arduino Pro or Pro Mini").
Next select the processor type (Tools->Processor->"ATmega328 (3.3v, 8MHz)").
Then select the serial port (Tools->Port->"/dev/ttyAMA0").

Open the 'Blink' example (File->Examples->Basics->Blink)

Now try uploading that to the Arduino to make sure everything is working (I like to edit the default values to create a distinct flashing pattern so I know it worked as most of the Arduinos I have tried usually have the blink program installed by the factory). 

Note: Flashing the firmware requires you to manually reset the Arduino (push the reset button) as soon as the IDE says uploading.

To upload the vPiP firmware first we need a copy of the vPiP repository.

In a terminal window run `git clone https://github.com/brianinnes/vPiP.git`

From the Arduino IDE, do 'File->Open'. Navigate to ../vPiP/Arduino/StepperDriver and open StepperDriver.ino.

Edit any of the settings as needed (see the vPiP wiki for details).

Upload the firmware to the Arduino and you should be ready to run vPiP!

Note: There is also an issue with vPiP not starting comms correctly as it is expecting the Arduino to reset as soon as a serial connection is established but that doesn't happen with the Pro Mini. You can get things running by pressing the reset button on the Pro Mini. I've found that running vPiP and waiting 10secs before resetting the Arduino seems pretty reliable.
