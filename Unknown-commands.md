| Class | CMD | Notes |
|-------|-----|-------|
| 0x00 | 0x00 ||
| 0x00 | 0x08 |args either 00000000 or 01000000|
| 0x00 | 0x33 |(Viper) Left hand/right hand switch, args: 0x00 right hand, 0x01 left hand|
| 0x00 | 0x87 |different return values|
| 0x00 | 0xb3 |See 0x33 (left/right hand mode)|
| 0x00 | 0xb5 |args 0100000000 or 0100100010|
| 0x00 | 0xb8 |args 00|
| 0x00 | 0xb9 |args 01|
| 0x02 | 0x0c |custom frame?|
| 0x02 | 0x12 |e.g. 011f00000000000000000000|
| 0x02 | 0x92 |len 7 or 9, 021f0000000000|
| 0x04 | 0x06 |custom frame?|
| 0x05 | 0x02 |probably set current onboard profile with param index|
| 0x05 | 0x08 |set onboard profile, first param is index probably and the rest unknown|
| 0x05 | 0x80 |Viper, args 01|
| 0x05 | 0x81 |Viper, args 0101|
| 0x05 | 0x8a |Viper, args 01|
| 0x06 | 0x80 |args 0000|
| 0x06 | 0x8e |some data as args|
| 0x0b | 0x03 |args either 000400 or 000401 or 000500 or 000501 - calibration stuff|
| 0x0b | 0x05 |calibration stuff|
| 0x0b | 0x09 |args 00040000 or 00050100|
| 0x0b | 0x0b |e.g. 00040300 - calibration stuff|
| 0x0d | 0x07 |args 000100, 000101, 000102, 000200, 000201, 000202|
| 0x0d | 0x83 |00000000000017171d2b2b2b|
| 0x0f | 0x02 |razer naga with 000008000000 for getting static color to work apparently|
| 0x0f | 0x80 |args 0519030612; 1532:0a24|