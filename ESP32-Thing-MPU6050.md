 MPU6050은 6축 IMU입니다. IMU에 대한 자세한 설명은 [여기](https://github.com/cchamchi/cansat/wiki/IMU%EC%84%BC%EC%84%9C)를 참고하세요

## HW연결

![](https://github.com/cchamchi/images/blob/master/esp32_mpu.png)
[Fritzing](https://github.com/cchamchi/images/blob/master/ESP32_MPU6050.fzz) 파일 다운 로드

VCC : 3.3V를 MPU6050의 3.3V와 연결

SDA : pin 21

SCL : pin 22

## SW Library 추가

Arduino IDE를 기준으로 설명합니다. (esp-idf아님) 우선 아두이노용 라이브러리를 추가합니다.
MPU6050은 I2C통신을 사용합니다. 따라서 I2C라이브러리와 MPU6050 두개의 라이브러리가 필요합니다.

[여기](https://github.com/jrowberg/i2cdevlib/archive/master.zip)를 클릭하여 i2cdevlib-master.zip을 다운받고 압축을 풀면 arduino 폴더안에 I2Cdev 와   MPU6050 폴더를 복사하여 arduino/library 폴더에 붙여넣습니다.

## Library 수정
위 라이브러리는 arduino를 위한 것이라서 ESP32 Thing에서 사용하려 할때 2가지 에러가 발생합니다.

### typedef error
MPU라이브러리와 ESP32 라이브러리 간에 data type선언이 달라서 생기는 에러입니다.

    In file included from /Users/lineplus/Documents/Arduino/esp32MPU6050/esp32MPU6050.ino:4:0:
    /Users/cchamchi/Documents/Arduino/libraries/MPU6050/MPU6050_6Axis_MotionApps20.h:63:24: error: conflicting 
    declaration 'typedef int8_t prog_int8_t'
             typedef int8_t prog_int8_t;
                            ^
    In file included from /Users/lineplus/Documents/Arduino/hardware/espressif/esp32/cores/esp32/WString.h:29:0,
                     from /Users/lineplus/Documents/Arduino/hardware/espressif/esp32/cores/esp32/Arduino.h:150,
                     from sketch/esp32MPU6050.ino.cpp:1:
    /Users/cchamchi/Documents/Arduino/hardware/espressif/esp32/cores/esp32/pgmspace.h:25:14: note: previous 
    declaration as 'typedef char prog_int8_t'
     typedef char prog_int8_t;

/Arduino/libraries/MPU6050/MPU6050_6Axis_MotionApps20.h  를 고치기로 했습니다.

기존의 선언을 막아버리고..  62 line 쯤에 있습니다.

        /*
        typedef int8_t prog_int8_t;
        typedef uint8_t prog_uint8_t;
        typedef int16_t prog_int16_t;
        typedef uint16_t prog_uint16_t;
        typedef int32_t prog_int32_t;
        typedef uint32_t prog_uint32_t;
         */

새로운 선언을 넣어 주세요

        typedef char prog_int8_t;
        typedef unsigned char prog_uint8_t;
        typedef short prog_int16_t;
        typedef unsigned short prog_uint16_t;
        typedef long prog_int32_t;
        typedef unsigned long prog_uint32_t;

### BUFFER_LENGTH 에러

BUFFER_LENGTH 가 없어서 생기는 에러 입니다. 아마 arduino보드라면 어딘가에 선언이 되어있나 봅니다.


    In file included from /Users/lineplus/Documents/Arduino/libraries/I2Cdev/I2Cdev.h:80:0,
                     from /Users/lineplus/Documents/Arduino/libraries/I2Cdev/I2Cdev.cpp:46:
    /Users/lineplus/Documents/Arduino/libraries/I2Cdev/I2Cdev.cpp: In static member function 'static int8_t 
    I2Cdev::readBytes(uint8_t, uint8_t, uint8_t, uint8_t*, uint16_t)':
    /Users/lineplus/Documents/Arduino/libraries/I2Cdev/I2Cdev.cpp:276:62: error: 'BUFFER_LENGTH' was not declared 
    in this scope
                 for (uint8_t k = 0; k < length; k += min(length, BUFFER_LENGTH)) {

Arduino/libraries/I2Cdev/I2Cdev.h에 선언을 넣습니다. 대략 83 line 쯤입니다. 

    // -----------------------------------------------------------------------------
    // Arduino-style "Serial.print" debug constant (uncomment to enable)
    // -----------------------------------------------------------------------------
    //#define I2CDEV_SERIAL_DEBUG

    #ifdef ARDUINO
        #if ARDUINO < 100
            #include "WProgram.h"
        #else
            #include "Arduino.h"
        #endif
        #if I2CDEV_IMPLEMENTATION == I2CDEV_ARDUINO_WIRE
            #define BUFFER_LENGTH 32
            #include <Wire.h>
        #endif
        #if I2CDEV_IMPLEMENTATION == I2CDEV_I2CMASTER_LIBRARY
            #include <I2C.h>
        #endif
    #endif

