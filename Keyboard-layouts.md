You can get the physical keyboard layout from your keyboard with the command `cat /sys/bus/hid/drivers/razerkbd/0*/kbd_layout` which outputs a 2-digit number.

Here's a list of known id-name mappings.

| number | layout |
| ------ | ------ |
|   01   | en_US |
|   02   | el_GR |
|   03   | de_DE |
|   04   | fr_FR |
|   06   | en_GB |
|   11   | it_IT |
|   12   | pt_PT |
|   81   | en_US_mac |

If your keyboard has another number than those, please open an issue with the 'number' and your keyboard layout (preferably including a photo of your keyboard).