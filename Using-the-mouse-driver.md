# WARNING: This page is very likely outdated and is only valid to a certain extent.
## Please don't follow it unless you know what you're doing!

# Mouse Driver
Inside the folder of the device binded to the driver there will be some of the following files (some should disappear if they are not supported by the mouse when we get multi-mouse support). For all the example commands shown you need to be **root** or in the `plugdev` group to run them.

## device_type - Device Type (Read only)
This file doesn't accept being written to but when it is read it will output a string identifying the type of device it is. I thought using this would be easier than remembering the USB vender/product IDs.

Example command:
```
$ cat device_type
Razer Mamba (Wired)
```

## device_mode - Set Device Mode
When 2 bytes are written it sets the device's mode.

There are 3 available modes:

  - 0x00, 0x00: Normal Mode
  - 0x03, 0x00: Driver Mode

When the device is set to Driver Mode, tilting the mouse wheel stops working, and the Up DPI and Down DPI buttons don't actually do anything, the Synapse actually changes the DPI for you. Am investigating the whole point of storing 5 DPI values in the mouse when you can just change them arbitrarily.

When read this file will output the current device mode, in the following format: `0:0`.

Example command:
```
$ echo -n -e "\x03\x00" > device_mode
```

## matrix_effect_breath - Breathing effect mode (Write only)
This is a complicated one. Breathing mode has 3 modes of operation. Mode 1 fading in and out using a single colour. Mode 2 is fading in and out between two colours. Finally mode 3 is fading in and out between random colours (there's a pattern, it's not random ;) ).

If 1 byte is written to it, random mode will be activated. (Technically any number of bytes as long as it's not 3 or 6).

If 3 bytes are written to it, single colour mode will be activated and the 3 bytes will be interpreted as RGB.

If 6 bytes are written to it, dual colour mode will be activated and the 3 bytes will be interpreted as RGB colour 1 and the last 3 bytes will be RGB colour 2.

Example commands:
```
$ echo -n "1" > matrix_effect_breath                              # Random Mode
$ echo -n -e "\xFF\x00\x00" > matrix_effect_breath                # Single mode (red)
$ echo -n -e "\xFF\x00\x00\x00\x00\xFF" > matrix_effect_breath    # Dual mode (red & blue)
```

## matrix_effect_custom (Write only)
Activates custom mode on the mouse, when the colours have been set it activates them.

This is normally called after writing to matrix_custom_frame.

Example command:
```
$ echo -n "1" > matrix_effect_custom
```

## matrix_effect_none - No effect mode (Write only)
This sets the Chroma to no effect mode. This file doesn't care what is written to it, just that something is written.

Example command:
```
$ echo -n "1" > matrix_effect_none
```

## matrix_effect_reactive - Reactive effect mode
This sets the mouse and dock into the reactive effect mode where it will illuminate for a period of time when mouse is clicked.

This file accepts 1 byte which denotes the speed. Must be in the range of 1-3, 1 being short, 3 being long. Then 3 bytes meaning RGB.

Example commands:
```
$ echo -n -e "\x01\x00\xFF\xFF" > matrix_effect_reactive
$ echo -n -e "\x03\xFF\x00\xFF" > matrix_effect_reactive
```
First commands is reactive mode where the mouse doesn't illuminate for that long with a cyan colour. The second is purple with the longest illumination time.

## matrix_effect_spectrum - Spectrum effect mode (Write only)
This mode the mouse will cycle though the colour spectrum. Doesn't care what's written to it.

Example command:
```
$ echo -n "1" > matrix_effect_spectrum
```

## matrix_effect_static - Static effect mode (Write only)
This mode the mouse and dock shows a single colour. It accepts 3 bytes representing RGB.

Example command:
```
$ echo -n -e "\xFF\x00\xFF" > matrix_effect_static
```

## matrix_effect_wave - Wave effect mode (Write only)
This mode sends colour waves across the mouse and dock. It accepts either 1 or 2 representing the direction of the wave Up or Down.

Example commands:
```
$ echo -n "1" > matrix_effect_wave
$ echo -n "2" > mode_wave
```

## matrix_brightness - Sets mouse and dock brightness (Write only)
This accepts integers from 0-255.

Example commands:
```
$ echo -n "0" > matrix_brightness
$ echo -n "255" > matrix_brightness
```

## matrix_custom_frame - Sets colour of mouse (Write only)
This command sets the LED segments of the mouse. It accepts 15 RGB values. I haven't mapped the position of the RGB to the mouse LEDs but I believe it goes down the left side, down the right side then ending on the middle mouse wheel LED.

Example command:
```
scripts/razer_mouse/driver/custom_effect.py
```
This creates a string of 15 random rgb colours and sets the mouse to that, then loops and does that a few times.

## device_serial - Gets the serial number from the device (Read only)
Gets the serial number from the device, usually 2 numbers then 13 digits in my experience.

Example command:
```
$ cat device_serial
XX1111111111111
```

## charge_level - Gets the battery level from the mouse (Read only)
Gets the battery percentage. It will be scaled from 0-255 so you'll have to divide by 255 and then multiply by 100.

Example command:
```
$ cat charge_level
128
```
As the battery percentage is `128`, `(128/255)*100≈50`

## charge_status - Gets the charging status (Read only)
If it outputs 1 then the device is charging, if it's 0 then the device is not charging. Useful to display charging symbol.

Example command:
```
$ cat charge_status
1
```

## charge_colour - Sets the charging colour (Write only)
This file accepts an RGB value (3 bytes) to set the charging colour.

Example command:
```
$ echo -n -e "\xFF\x00\xFF" > charge_colour
```
This sets charging colour to purple.

## charge_effect - Sets the charging effect (Write only)
This file accepts either 0x00 (use current mouse effect) or 0x01 (use the charge colour set by `set_charging_colour`).

Example command:
```
$ echo -n -e "\x01" > charge_effect
```
This sets mouse to use the colour defined by `set_charging_colour`.

## device_idle_time - Sets the time before the mouse goes idle (Write only)
This file accepts the number of seconds written in ASCII. Currently the kernel driver limits you to a max of 15 minutes (900secs) as this is the max in the Windows driver.

Example command:
```
$ echo -n -e "120" > device_idle_time
```
This means the mouse will turn off after 2 minutes of inactivity.


## charge_low_threshold - Sets the battery percentage before the mouse flashes due to low battery (Write only)
This file accepts an ASCII number of a battery percentage to set the threshold at. The number you must write needs to be 100 scaled to 0->255. It's been capped at a max of 25% as this is the same as the windows driver. God the mouse is super annoying when it starts flashing. Although you could set it as low as 1%, I would recommend 10%.

Example command:
```
$ echo -n -e "\x0C" > charge_low_threshold
```
This means the mouse will flash when the battery is lower than 5%. `(5/100)*255=12.75≈0x0C`

## dpi - Sets the mouse's DPI in the X and Y direction
This file sets the DPI in the X and Y direction (yes they can be different, it's ridiculous). This file accepts 2 or 4 bytes, aka 2 unsigned shorts in big-endian format (byte 0 is the high order). See the python file provided.

Example command:
```
$ scripts/razer_mouse/driver/set_mouse_dpi.py
```

## poll_rate - Sets the mouse's poll rate
This file sets the poll rate. It can be either 125, 500 or 1000.

Example command:
```
$ echo -n "1000" > poll_rate
```