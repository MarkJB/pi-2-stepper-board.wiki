Start by soldering in the header pins.

[[images/IMG_20160419_185956956.jpg]]

Next solder the capacitors C1 & C2 (100uF 25v). Note the polarity. Negative on capacitor to the white pad on PCB.

[[images/IMG_20160419_190636823.jpg]]

Next solder in the push switch SW1 and LED D1. Note the polarity of the LED if fitting a single colour LED. The flat notch should face toward the header pins. (v1.01b boards support bi-colour LEDS which will work whatever way round you solder it, but the expected colours it then displays might be wrong - will update if/when I try it). 

[[images/IMG_20160419_191705519.jpg]]

Next solder R1 (330R).

[[images/IMG_20160419_191819566.jpg]]

Next solder in the female headers (don't forget the 2 pin header for the Arduino (A5 & A5 pins))

[[images/IMG_20160419_202215819.jpg]]

Next solder in the power switch.

[[images/IMG_20160419_202343291.jpg]]

Then the DC connector

[[images/IMG_20160419_202450145.jpg]]

Then the 40pin GPIO socket (it is fitted to the bottom of the board so the board can be pushed onto the GPIO header pins on the Raspberry Pi)

[[images/IMG_20160419_204205203.jpg]]

Danger Will Robinson! Danger! DO NOT FIT THE JUMPER PINS TO P10 YET!!! DO NOT FIT ANY OTHER COMPONENTS YET!!!

With P10 unjumpered the HAT will not supply power to the Raspberry Pi (unless the back-feed surface mount components have been populated) so while it should be safe to plug the board into the Pi, it is safer to wait until you have adjusted the DC2DC module.

With P10 unjumpered, fit the DSUN DC2DC module (solder the header pins to the bottom of the module if not done already) noting the correct polarity indicated by the arrow. 

Next connect the DC power (12-24v @ ~25W), slide the power switch to 'On' and measure the output voltage of the DC2DC module on the two pins nearest the Arduino. Note: The DC voltage from your chosen PSU will be directly connected to the stepper drivers and will also be present on the Aux headers that also provide Vin. To that end, its probably safer to stick to a 12v PSU.

[[images/adjusting_dc2dc.jpg]]

Adjust the potentiometer until the output voltage is between 5v and 5.25v (this voltage will be going directly into your Raspberry Pi without any circuit protection so if the voltage you set is above 5.25v you will probably kill your Raspberry Pi - I take no responsibility for any damage caused - you have been warned! Repeatedly... Oh yeah, did I mention that this could kill your Raspberry Pi? 

With the voltage set correctly, turn the power off and fit the Arduino. Turn the power on again and some LEDs should light up on the Arduino. Measure the voltage at pin 6 and 7 of P7 (SPI Aux). It should be 3.3v supplied by the Arduino.

Turn the power off again and plug your board into your Raspberry Pi, remove the DC2DC module and fit a jumper to P10 (if not using the surface mount back-feed circuit). Refit the DC2DC module. Turn on the power and your Raspberry Pi should boot.

If all is well, shutdown the Pi and turn off the power and fit the stepper drivers.

Next is the software config - setting up the serial port to work with the GPIO pins as a bit of a faff - stream line the process and document here.

Once the serial port is working you can update the firmware directly from the Pi by installing the Arduino IDE (should also document the command line procedure for programming the Arduino). 

Install the Arduino IDE with `sudo apt-get install arduino`

It should do its thing and create an 'Electronics' entry in the program menu. Run the IDE from there.

Flashing the firmware requires you to manually reset the Arduino (push the reset button) as soon as the IDE says uploading.

There is also an issue with vPiP not starting comms correctly as it is expecting the Arduino to reset as soon as a serial connection is established but that doesn't happen with the Pro Mini. You can get things running by pressing the reset button on the Pro Mini.

Thats all I have right now...