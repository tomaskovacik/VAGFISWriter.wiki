# Basic theory of connection

If your radio has these pins on sticker ENA/CLK/DATA you can use this library to read data send from radio.

Here is picture of pinout of radio with pin descriptions and highlighted pins which need to be used + ground of corse!

![Radio pinout](https://raw.githubusercontent.com/wiki/tomaskovacik/VAGFISReader/radio_pinouts.png)

This option on some radios need to be enabled, search internet about this, here are few pages of rosstech wiki talking about it:

[Ross-Tech wikipage about coding Audi radios 1st generation.](http://wiki.ross-tech.com/wiki/index.php/Audi_Radio_Generation_I)

So if your radio has these pins you are good to go.

## There are 2 scenarios:
 * for 5V MCU 
 * no 5V logic MCU

## 5V MCU

This scenario is pretty straight forward scenario as logic lines of this protocol are 5V and mcu is 5V, so no need to any voltage adjustment, only some protection resistors can be put on input of mcu to protect it in case 12V is connected on these pins.

## no 5V logic MCU

In this scenario logic level are different and they need to be adjusted, lowered to be exact, so [voltage divider](https://en.wikipedia.org/wiki/Voltage_divider) need to be used or [level shifter](https://en.wikipedia.org/wiki/Level_shifter) [one like this will do](https://www.aliexpress.com/item/link/32848959234.html).

### Using voltage dividers

This is straight forward if we are talking about voltage dividers, on input we put 5V line of radio, one voltage divider for each line, and output to 3V3 MCU and ground to ground. But it is not all, as we are using 3V3 MCU, internal [pull-up](https://en.wikipedia.org/wiki/Pull-up_resistor) will not work reliably so we need to introduce external one, as these need to be on 5V side (on radio side).

[![schematics on easyeda](https://image.easyeda.com/histories/c92486c43a784da49379b8b66d5a22bf.png)](https://easyeda.com/tomas.kovacik/vagfisreader_voltage_dividers)

## Using active level shifters

In case of active level shifters, this is same, input goes to radio and output to 3V3 MCU, ground to ground and do not forget active level shifters require additional power to be applied, high and low voltage on corresponding pins, consult your exact board manufacturer manual. Additionaly, as these level shifters have internal pull-ups on both sides ([see here](https://learn.sparkfun.com/tutorials/retired---using-the-logic-level-converter)), and based on fact that enable line is bidirectional, and it idle state is low by design (we can't change it), we must introduce stronger pull-downs on enable line, on both side (high and low voltage). Based on level shifter you have on hand use resistor with half size value as pull down, in my case I use 4k7 resistors.

[![schematics on easyeda](https://image.easyeda.com/histories/3bd5b8d8b906481692fe7d9763268a0d.png)](https://easyeda.com/tomas.kovacik/vagfisreader_level_shifter)
