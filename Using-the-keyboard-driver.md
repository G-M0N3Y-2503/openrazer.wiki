# WARNING: This page is very likely outdated and is only valid to a certain extent.
## Please don't follow it unless you know what you're doing!

# Keyboard Driver
Inside the folder of the device binded to the driver there will be some of the following files (some should disappear if they are not supported by the keyboard when we get multi-keyboard support). For all the example commands shown you need to be **root** or in the `plugdev` group to run them.

**Example of the device path:**

    /sys/bus/hid/drivers/razerkbd/<DEVICE ID>/


## device_type - Device Type (Read only)
This file doesn't accept being written to but when it is read it will output a string identifying the type of device it is. I thought using this would be easier than remembering the USB vender/product IDs.

Example command:
```
$ cat device_type
Razer BlackWidow Chroma
```

## device_mode - Set Device Mode
When 2 bytes are written it sets the device's mode.

There are 3 available modes:

  - 0x00, 0x00: Normal Mode
  - 0x03, 0x00: Driver Mode

When the device is set to Driver Mode, M1 to M5 begin working.

M1 generates keycode 191 and M5 generates 195.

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

## matrix_effect_starlight - Starlight effect mode (Write only)
This is another complicated one. Starlight has 3 modes of operation. Mode 1 uses single colour. Mode 2 uses two colours. Finally mode 3 uses random colours.

If 1 byte is written to it, random mode will be activated and the written byte is for speed.

If 4 bytes are written to it, single colour mode will be activated. The first byte is for speed, and the last 3 bytes will be interpreted as RGB.

If 7 bytes are written to it, dual colour mode will be activated. The first byte is for speed, the next 3 bytes will be interpreted as RGB colour 1 and the last 3 bytes will be RGB colour 2.

Example commands:
```
$ echo -n -e "\x02" > matrix_effect_starlight                            # Random Mode
$ echo -n -e "\x02\xFF\x00\x00" > matrix_effect_starlight                # Single mode (red)
$ echo -n -e "\x02\xFF\x00\x00\x00\x00\xFF" > matrix_effect_starlight    # Dual mode (red & blue)
```

## matrix_effect_custom (Write only)
This command draws the current frame stored in the keyboards memory. The frame can be set using `matrix_custom_frame`. Some keyboards do have the functionality to store multiple frames but I've been told it can wear down flash memory and there's no benefit anyway as spamming frames is what Synapse does and that gets along just fine.

This is normally called after writing to matrix_custom_frame.

Example command:
```
$ echo -n "1" > matrix_effect_custom
```

## game_led_state - Game mode LED state
The reason the Chroma and Ultimate 2013 keyboards have 2 Keyboard interfaces is that one is used solely for game mode. The 2nd keyboard device is just like a normal keyboard but it's missing the super key, bit of an over-the-top way to disable the super key in my opinion.

Writing a 1 will enable the game mode LED, writing a 0 will disable it.

Example commands:
```
$ echo -n "1" > game_led_state
$ echo -n "0" > game_led_state
```

## macro_led_state - Macro LED state
This turns the macro LED on/off.

Example commands:
```
$ echo -n "1" > macro_led_state
$ echo -n "0" > macro_led_state
```

## macro_led_effect - Macro LED effect
If 1 is written to this file, the macro LED begins blinking. The macro LED must be already on for this to happen.

Example commands:
```
$ echo -n "1" > macro_led_effect
$ echo -n "0" > macro_led_effect
```

## key_super - Super key disable toggle
This file allows disabling the Super key.

Writing a 0x01 disables that key, while 0x00 enables it.

Example commands:
```
$ echo -n -e "\x1" > key_super
$ echo -n -e "\x0" > key_super
```

## key_alt_f4 - Alt-F4 key combo disable toggle
This file allows disabling Alt-F4.

Writing a 0x01 disables that key combo, while 0x00 enables it.

Example commands:
```
$ echo -n -e "\x1" > key_alt_f4
$ echo -n -e "\x0" > key_alt_f4
```

## key_alt_tab - Alt-Tab key combo disable toggle
This file allows disabling Alt-Tab.

Writing a 0x01 disables that key combo, while 0x00 enables it.

Example commands:
```
$ echo -n -e "\x1" > key_alt_tab
$ echo -n -e "\x0" > key_alt_tab
```

## matrix_effect_none - No effect mode (Write only)
This sets the Chroma to no effect mode. This file doesn't care what is written to it, just that something is written.

Example command:
```
$ echo -n "1" > matrix_effect_none
```

## matrix_effect_reactive - Reactive effect mode (Write only)
This sets the keyboard into the reactive effect mode where your last few key presses illuminate for a period of time.

This file accepts 1 byte which denotes the speed. Must be in the range of 1-3, 1 being short, 3 being long. Then 3 bytes meaning RGB.

Example commands:
```
$ echo -n -e "\x01\x00\xFF\xFF" > matrix_effect_reactive
$ echo -n -e "\x03\xFF\x00\xFF" > matrix_effect_reactive
```
First command is reactive mode where the keys don't illuminate for that long with a cyan colour. The second is purple with the longest illumination time.

## matrix_effect_spectrum - Spectrum effect mode (Write only)
This mode the keyboard will cycle though the colour spectrum. Doesn't care what's written to it.

Example command:
```
$ echo -n "1" > matrix_effect_spectrum
```

## matrix_effect_pulsate - Pulsing effect mode (Write only)
This is only available for the Razer BlackWidow Ultimate 2013, and for other non-Chroma/non-Ultimate devices. This mode just fades in and out.

Example command:
```
$ echo -n "1" > matrix_effect_pulsate
```

## matrix_effect_static - Static effect mode (Write only)
This mode the keyboard shows a single colour. It accepts 3 bytes representing RGB.

**Note**: if used on the Razer BlackWidow Ultimate, the files doesn't care what is written to it, it will just set the keyboard to static mode.

Example command:
```
$ echo -n -e "\xFF\x00\xFF" > matrix_effect_static
```

## matrix_effect_wave - Wave effect mode (Write only)
This mode sends colour waves across the keyboard. It accepts either 1 or 2 representing the direction of the wave Right or Left.

Example commands:
```
$ echo -n "1" > matrix_effect_wave
$ echo -n "2" > matrix_effect_wave
```

## matrix_brightness - Sets keyboard brightness (Write only)
This accepts integers from 0-255. Not sure of the keyboards actual brightness resolution but it seems pretty good. 0 for off and 255 for max brightness.

Example commands:
```
$ echo -n "0" > matrix_brightness
$ echo -n "255" > matrix_brightness
```

## logo_led_state - Sets the on/off state of the Blade Stealth lid logo (Write only)
This accepts either a 0 or 1 to disable or enable the LED. No brightness control is available.

Example commands:
```
$ echo -n "0" > logo_led_state
$ echo -n "1" > logo_led_state
```

## profile_led_red - Enables first profile LED on Razer keypads
Self-explanatory, but the LED actually is yellow.

Example commands:
```
$ echo -n "1" > profile_led_red
$ echo -n "0" > profile_led_red
```

## profile_led_green - Enables second profile LED on Razer keypads
Self-explanatory.

Example commands:
```
$ echo -n "1" > profile_led_green
$ echo -n "0" > profile_led_green
```

## profile_led_blue - Enables third profile LED on Razer keypads
Self-explanatory.

Example commands:
```
$ echo -n "1" > profile_led_blue
$ echo -n "0" > profile_led_blue
```

## matrix_custom_frame - Sets colour of keyboard row (Write only)
This command sets a row on the keyboard. It accepts 22 RGB values, a row index, a row start and row stop. The first byte should be the row index (0-5), the second should be row start (0-21), then row stop (0-21, should be greater than row start) and then (rowStop-rowStart+1) RGB values. You can specify multiple concatenated `matrix_custom_frame` values and the driver will send them to the keyboard in sequence. **Note** if you specify a row start and row stop that spans less than the entire keyboard length you should only specify the RGB bytes that you need.

You can concatenate these byte strings, the driver will run each section like if it were called multiple times.

Example command:
```
dev_path="/sys/bus/hid/drivers/razerkbd/0003:1532:0203.0050"
for row_index in 0 1 2 3 4 5
do
    echo -n -e "\x$row_index\x0\x15\x0\x0\x0\xFF\xFF\x0\x0\x0\x0\x0\x0\x0\x0\x0\x0\x0\x0\x0\x0\x0\x0\x0\x0\x0\x0\x0\x0\x0\x0\x0\x0\x0\x0\x0\x0\x0\x0\x0\x0\x0\x0\x0\x0\x0\x0\x0\x0\x0\x0\x0\x0\x0\x0\x0\x0\x0\x0\x0\x0\x0\x0\x0\x0\x0\x0\x0" > $dev_path/matrix_custom_frame
done
echo -n "1" > $dev_path/matrix_effect_custom
```
Set dev_path to be the path to your active device. This "should" set the Escape, Backtick, Tab, CapsLk, Shift and left Ctrl key to yellow.

## device_serial - Gets the serial number from the device (Read only)
Gets the serial number from the device, usually 2 letters then 13 digits in my experience.

Example command:
```
$ cat device_serial
XX1111111111111
```

## firmware_version - Gets the firmware version from the device (Read only)
Gets the firmware version from the device.

Example command:
```
$ cat firmware_version
v1.0
```