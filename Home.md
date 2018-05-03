## Introduction

Raspy UAV project is a UAV (quad-copter) pilot project based easy-to-find HW and SW components like Ardupilot, Raspberry Pi2_ board, _NAVIO_ operating system and the following specific units:

* MPU9250 Inertial Sensor and compass (via I2C)
* MS5611 barometer (via I2C)
* PCA9685 PWM generator  (via I2C)
* PIC18FJ11 for the RC input, battery and sonar monitor (via I2C, see RaspySensorBoard repo) 
* uBLOX M6N GPS module (via SPI)

The big advantage of this setup is that there is no need for a PCB because each one is already provided with its own and only needs power and data connection (I2C, SPI). So it is very easy to integrate the whole system. 
The focus of this pilot project is then to act as a low-cost baseline for easy HW/SW extensions, paving the way for possible new applications.

### First test flight video

[![First Raspy UAV Test](https://github.com/windchaser365/RaspyUav/blob/master/docs/img/IMG_20170506_125753_500.jpg)](https://youtu.be/0erusrj6qt0 "First Raspy UAV Test")