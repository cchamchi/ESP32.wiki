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

위 라이브러리는 arduino를 위한 것이라서 ESP32 Thing에서 사용하려 할때 2가지 에러가 발생합니다.




