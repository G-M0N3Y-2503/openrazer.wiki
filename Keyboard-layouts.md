Currently the `cat /sys/bus/hid/drivers/razerkbd/0*/test` command shows you the physical layout of your keyboard.

Here's a list of known id<=>name mappings.

| number | layout |
| ------ | ------ |
| 010000 | en_US |
| 018100 | **unknown**[[1]](https://cloud.githubusercontent.com/assets/6816108/23082639/31917134-f528-11e6-8171-b8cc1da89699.jpg) |
| 030000 | de_DE |
| 060000 | en_GB |

If you have a supported keyboard yourself, feel free to add an unknown ID (+physical layout) to the list.