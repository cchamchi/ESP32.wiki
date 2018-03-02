# Introduction
SparkFun ESP32는 인기를 끌어던 ESP8266의 Super-charged 버전인 Espressif’s ESP32를 위한 종합적인 개발 플랫폼이다. ESP8266과 같이, ESP32는 WiFi호환 마이크로 컨트롤러에 추가적으로 블루투스 저에너지(예:BLE, BT4.0)를 지원하고 SmartI/O 핀이 30개나 지원된다. ES32의 강력한 기능과 다재 다능함은 앞으로 여러 해 동안 IoT기반을 구축하고 IoT와 연결된 프로젝트를 만드는 데 도움을 줄것입니다.

![](https://cdn.sparkfun.com/r/500-500/assets/parts/1/1/5/6/4/13907-01.jpg)

The SparkFun ESP32 Thing equips the ESP32 with everything necessary to program, run, and develop on the wonderchip. In addition to the WiFi/BLE SoC, the Thing includes an FTDI FT231x, which converts USB to serial, and allows your computer to program and communicate with the microcontroller. It also features a lithium-polymer (LiPo) battery charger, so your ESP32 project can be truly wireless. Additionally, the board includes a handful of LEDs and buttons to aid in your development.

# Hardware Overview

Espressif’s ESP32 is one of the most unique microcontrollers on the market. Its laundry list of features include:

* Dual-core Tensilica LX6 microprocessor
* Up to 240MHz clock frequency
* 520kB internal SRAM
* Integrated 802.11 BGN WiFi transceiver
* Integrated dual-mode Bluetooth (classic and BLE)
* 2.2 to 3.6V operating range
* 2.5 µA deep sleep current
* 32 GPIO
* 10-electrode capacitive touch support
* Hardware accelerated encryption (AES, SHA2, ECC, RSA-4096)
The ESP32 Thing is designed to surround the ESP32 with everything necessary to run and program the microcontroller, plus a few extra goodies to take advantage of the chip’s unique features.

![](https://cdn.sparkfun.com/assets/learn_tutorials/5/0/7/top-annotated.jpg)

# Peripherals and I/O

The ESP32 features your standard fare of hardware peripherals, including:

* 18 analog-to-digital converter (ADC) channels
* 3 SPI interfaces
* 3 UART interfaces
* Two I2C interfaces
* 16 PWM outputs
* 2 digital-to-analog converters (DAC)
* Two I2S interfaces
And, thanks to the chip’s pin multiplexing feature, those peripherals can be connected to just about any of the 28 broken out I/O pins. That means you decide which pins are RX, TX, MISO, MOSI, SCLK, SDA, SCL, etc.

There are, however, a few hardware features – namely the ADC and DAC – which are assigned static pins. The graphical reference below helps demonstrate where you can find those peripherals (click to embiggen!).

![](https://cdn.sparkfun.com/r/600-600/assets/learn_tutorials/5/0/7/esp32-thing-graphical-datasheet-v02.png)
