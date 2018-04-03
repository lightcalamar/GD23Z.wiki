# Configuration library

## Define pins

All the settings are made in the file **GD23Z.h**
Depending on your MCU and screen type you will have to modify some parameters.

The screen only defines the type of chip and its rotation, are the two most important points. It will be documented by default pins

## For Arduino UNO, MEGA, Due, Teensy 2 Teensy 3/5-6
Default pin;

`#define CS         10  // Riverdi NHD`
`#define SD_PIN      5  // Riverdi NHD`

alternative:

 //#define CS          8  // gameduino 2/3
 //#define SD_PIN      9  // gameduino 2/3

## For ESP8266
Default pin;

`#define CS         D8`
`#define SD_PIN     D9 `