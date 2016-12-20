The Raspberry Pi has a number of General Purpose I/O (GPIO) pins that make up a reasonable subset of the 40-pin header on the board (26-pin for earlier models).

Each of this pins is software programmable, with a number of different possible functions. The most basic two functions any pin can perform are to be configured as a digital input or a digital output.

Depending on the specific pin, a number of additional functions are avilable, handing off control of the pin to one of the other peripherals such as the [PWM](PWM).

GPIO is covered in p89–104, particularly of note is the table of alternate functions on p102–103.

## Numbering

Probably the most difficult thing to understand is the multiple overlapping numbering schemes that are used for the Raspberry Pi's header pins and GPIOs, depending exactly which reference you're using.

![Rasperry Pi Pinout](images/pinout.png)

We can rationally use one of two numbering schemes:

 * the Pin number on the header
 * the GPIO number on the Broadcom chip

I suggest using the Broadcom numbering, since that's what the datasheet uses. Most breakouts, such as the [Adafruit Pi T-Cobbler](https://www.adafruit.com/product/2028) use the Broadcom numbering as well.

Watch out when using tools such as the `gpio` tool from [Wiring Pi](http://wiringpi.com), that uses its own GPIO numbering scheme that doesn't match either the pins or the Broadcom datasheet! Pass the `-g` flag to force Broadcom numbering.

Just remember that when you work with GPIO 17, that isn't the same as Pin 17.

## Availability

The second thing to notice is that some of the pins on the header are already assigned to other peripherals by default, and not GPIO. These are shown on the pinout above, but specifically:

 * GPIO 2 and 3 are mapped to I²C
 * GPIO 14 and 15 are mapped to UART
 * GPIO 7, 8, 9, 10, and 11 are mapped to SPI

You'll also notice that there are gaps in the numbering and some GPIOs are not on the pinout:

 * GPIO 0 and 1 are used for the ID SD and ID SC EEPROM pins, and cannot be re-used.
 * GPIO 28–53 are mentioned in the specification but unavailable on the header.

