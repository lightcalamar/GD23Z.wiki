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

`#define SD_PIN     D9`

## For ESP32
Default pin;

`#define CS          5`

`#define SD_PIN      4`

## For STM32F
Default pin;

`#define CS           PA4 //SPI1   F767ZI`

`#define SD_PIN      PA11 //SPI2   F767ZI`
(This pin defines CS for the microSD reader)
This ejemple for STM32F767,

 for other boards, check your definition of the file generated in your STM32GENERIC, for example; /home/arduino-1.8.5/hardware/STM32GENERIC/STM32/system/STM32F4/ and here you will find the defined pins.

Choose the file of your boards and examine the pins of SPI1 and SPI2