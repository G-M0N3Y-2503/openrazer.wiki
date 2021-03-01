You can get the physical keyboard layout from your keyboard with the command `cat /sys/bus/hid/drivers/razerkbd/0*/kbd_layout` which outputs a 2-digit number.

Here's a list of known id-name mappings.

| number | layout | string |
| ------ | ------ | ------ |
|   01   | en_US | US         |
|   02   | el_GR | Greek      |
|   03   | de_DE | German     |
|   04   | fr_FR | French     |
|   05   | ru_RU | Russian    |
|   06   | en_GB | UK         |
|   07   | ????? | Nordic     |
|   0A   | tr_TR | Turkish    |
|   0C   | ja_JP | Japanese   |
|   0F   | de_CH | Swiss German |
|   10   | es_ES | Spanish    |
|   11   | it_IT | Italian    |
|   12   | pt_PT | Portuguese |
|   81   | en_US_mac | US-mac |

If your keyboard has another number than those, please open an issue with the 'number' and your keyboard layout (preferably including a photo of your keyboard).