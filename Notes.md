I have gotten the Arduino Uno and Pro Mini 5V to work, but I can't get the Pro Mini 3.3V to work, even with a 3.3V FTDI cable. ???

The LCD requires 5V; it will add some noise to the system if you try to power it from a USB port. 9V batteries don't have this problem. See the sketch SparkfunSerialLCD2-input. Either uses RX/TX pins (subject to interference from programmer) or use 2 pins and SoftwareSerial library.

The OLED from Adafruit now works. It may run off of 3.3V, but I haven't tried yet. works with Adafruit_CharacterOLED sketch. When you start up, the display shows some nonsense characters that only disappear when you press reset. Uses seven pins. 

**The MPL11542 pressure sensor works easily using the example sketches and library from Adafruit. Temp and pressure seem accurate but needs testing. 5V or 3.3V; Uses I2C & Wire library; pins A4 & A5.

The BMP085 pressure sensor works great using the Adafruit Unified sensor library and the BMP085 library. Temp and pressure seem accurate. 3.3V from the Uno seems to work fine. Uses I2C, so A4 & A5.

The SCP1000 pressure sensor works from code found here: [http://www.arduino.cc/en/Tutorial/BarometricPressureSensor](http://www.arduino.cc/en/Tutorial/BarometricPressureSensor) but the pressure readings were not accurate. Temp seemed okay. Also, this sensor uses 3.3V and 5 pins for SPI, include some needed for the OLED.

----------------------------------------------------------

**The AM2302 humidity sensor works easily using the example sketches and library from Adafruit. Temp and humidity seem accurate, but it needs testing. When you breathe on it, it take a long time for humidity to decrease. 5V or 3.3V; Uses single digital pin (not Dallas One Wire)

The SHT15 humidity sensor works great with a sketch from [http://bildr.org/2012/11/sht15-arduino/](http://bildr.org/2012/11/sht15-arduino/). Runs at 5V or 3.3V. Uses 2 pins.
