#### 2 line LCD with I2C

Somehow I bought an 2 Line LCD with a I2C control board attached on it. Internet seller had no clue what this was but the product name. Search the internet and found the same looking one.

https://arduino-info.wikispaces.com/LCD-Blue-I2C

My board is named with `I2C LCD DISPLAY VERSION 1`. But as if it was some clone or something, it was working with address 0x3f.
```
LiquidCrystal_I2C lcd(0x27, 2, 1, 0, 4, 5, 6, 7, 3, POSITIVE);  // Set the LCD I2C address
```

#### Working with Arduino Pro mini

1) The library.

Downloaded from https://bitbucket.org/fmalpartida/new-liquidcrystal/downloads page.
* [LiquidCrystal_V1.2.1.zip](https://bitbucket.org/fmalpartida/new-liquidcrystal/downloads/LiquidCrystal_V1.2.1.zip)

2) Extract to `Arduino/libraries` folder

There should be `LiquidCrystal` folder in `libraries` folder.

3) Selecting board

* Board: Arduino Pro or Pro Mini
* Processor: ATmega328, 5V, 16MHz
  * My board looks like a clone, works in 3.3V but clock seems to work in 16MHz
  * Selecting process voltage seems no difference. Only clock depends on `delay` command
* Port: /dev/ttyUSB0
* Programmer: ArduinoISP

4) Uploading

* Compile on Arduino IDE
* Press board reset button and hold down
* Upload on Arduino IDE
* when message starts with `Sketch uses...` appear, release the reset button
