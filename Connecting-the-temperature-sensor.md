## Getting started with temperature monitoring on your Raspberry Pi
### What you'll need
- You will need the [DS18B20 Waterproof Digital Temperature Sensor](https://www.adafruit.com/product/381) for monitoring the temperatures.
- In addition, you will need [Female to Female jumper wires](https://shop.pimoroni.com/products/jumper-jerky)

### Connecting the sensor to your RPi
- Unpack the temperature sensor and resistor
- Strip of three F2F Jumper Wires; one blue, one red, one yellow (you can take any color you'd like, but choosing these three makes things easier
- Connect the jumper wires to the RPi's GPIO, exactly like in the picture below:
![Connecting the jumpers to the GPIO pins](https://raw.githubusercontent.com/mortea15/BrewSource-RPi/master/brewpics/gpio-to-jumpers.jpg)

- After connecting the jumpers to the GPIO-pins, you'll need to connect the temperature sensor (DS18B20) to the jumper wires:
![The resistor and DS18B20 connected to the jumpers](https://raw.githubusercontent.com/mortea15/BrewSource-RPi/master/brewpics/jumpers-to-dsb1820.jpg)
**Place the wires exiting the _tube_ of the DS18B20's yellow wire into the end of the yellow jumper.**
**Repeat the process for the blue and red as well. After connecting the cables with the jumpers, insert the resistors _feet_ into the end of the red and the yellow jumper, like in the picture.**

And you're done connecting the temperature sensor!
### After connecting the DS18B20, follow the [next guide](https://github.com/mortea15/BrewSource-RPi/wiki/Setup-Guide) to start monitoring!

![Overlook of the RPi with a DS18B20 and a camera](https://raw.githubusercontent.com/mortea15/BrewSource-RPi/master/brewpics/overlook-with-cam.jpg)