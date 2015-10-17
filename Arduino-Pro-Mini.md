[Arduino Pro Mini](https://www.arduino.cc/en/Main/ArduinoBoardProMini) comes with TTL Serial, not USB, so is quite cheap.


#### Problem 1: `programmer is not responding`
When using with PL2303 USB to Serial TTL, and some other devices may be, IDE fails to flash like
```
Sketch uses 1,030 bytes (3%) of program storage space. Maximum is 30,720 bytes.
Global variables use 9 bytes (0%) of dynamic memory, leaving 2,039 bytes for local variables. Maximum is 2,048 bytes.
avrdude: stk500_recv(): programmer is not responding
avrdude: stk500_getsync() attempt 1 of 10: not in sync: resp=0x00
avrdude: stk500_recv(): programmer is not responding
```

If you search the internet some say pressing and releasing `RESET` at particular moment flash is done with success. But for my case it always failed.

##### Reason: baud rate should be 57600

You need to set the baud rate to 57600. My guess is that 3.3V 8MHz clock is half of 5V 16MHz so that have to change the default baud rate 115200 in half.

In the arduino folder, edit `avrdude.conf` file

```
vi /(path to arduino folder)/arduino-1.6.5-r5/hardware/tools/avr/etc/avrdude.conf
```

Search for below block
```
programmer
  id    = "arduino";
  desc  = "Arduino";
  type  = "arduino";
  connection_type = serial;
;
```
And add `baudrate = 57600;` like below

```
programmer
  id    = "arduino";
  desc  = "Arduino";
  type  = "arduino";
  connection_type = serial;
  baudrate = 57600;
;
```

And now restart `Arduino IDE`, and in the `Tools` menu, select `Arduino as ISP` as the `Programmer`

And when you click on the `Upload` toolbar button, press and release `RESET` button on the Board
right after the `Sketch uses...` message appears. I didn't had to hold down the `RESET` button for some seconds, just press and release fast.

When uploading is a success, you can `Done Uploading` in the middle of the IDE, right above the message window of the IDE.


##### Flashing in the command line

1. Save the program in the IDE
2. Press `check` button(the first one) in the toolbar to compile
3. In the menu, select `Sketch` > `Export compiled binary`
4. `Hex` output file will be create where file is saved
5. Flash with options. This is for my case.
```
~/bin/arduino-1.6.5-r5/hardware/tools/avr/bin/avrdude -v -b57600 \
-patmega328p -P/dev/ttyUSB0 -carduino \
-C$HOME/bin/arduino-1.6.5-r5/hardware/tools/avr/etc/avrdude.conf \
-Uflash:w:./Blink.cpp.eightanaloginputs.hex:i
```
6. When you see this message, press and release `RESET` fast, say for 0.1 second
```
avrdude: Version 6.0.1, compiled on Apr 14 2015 at 18:03:40
         Copyright (c) 2000-2005 Brian Dean, http://www.bdmicro.com/
         Copyright (c) 2007-2009 Joerg Wunsch
```

##### Auto RESET with capacitor

Connect 0.1uf capacitor between `RESET` and `DTR` pin. This will triggle `RESET` just before flashing.

Sometimes works, but not always. I've to find out why...