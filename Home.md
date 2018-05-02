## Introduction

Raspy UAV project is a quad-copter drone based on low-cost hardware components. Specifically, _Raspberry Pi2_ board, _NAVIO_ operating system, a self-built board for RC data acquisition (see https://github.com/windchaser365/RaspySensorBoard); 

* MPU9250 Inertial Sensor and compass communicating via SPI
* MS5611 barometer via I2C
* PCA9685 PWM generator (_Adafruit 16-Channel_ 12-bit PWM/Servo Driver)
* PIC18FJ11 for the RC input, battery and sonar monitor (see RaspySensorBoard repo) 
* uBLOX M8N GPS module via SPI

Communication between Raspberry and sensor board is based on I2C protocol where Raspberry acts as master and the uC as slave. Data acquisition occurs periodically at a rate high enough to guarantee safe control of the aircraft.

### First test flight video

[![First Raspy UAV Test](https://github.com/windchaser365/RaspyUav/blob/master/docs/img/IMG_20170506_125753_500.jpg)](https://youtu.be/0erusrj6qt0 "First Raspy UAV Test")