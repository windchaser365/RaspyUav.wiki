## Introduction

Raspy UAV project is a quad-copter drone integration based on low-cost hardware components. Specifically, Raspberry Pi2, NAVIO operating system a self-built board based on PIC18 series uC for RC data acquisition (see https://github.com/windchaser365/RaspySensorBoard). Finally, servo control benefits from Adafruit 16-Channel 12-bit PWM/Servo Driver which is a very cheap and easily available board.
Communication between Raspberry and sensor board is based on I2C protocol where Raspberry acts as master and the uC as slave. Data acquisition occurs periodically at a rate high enough to guarantee safe control of the aircraft.

### First test flight video

[![First Raspy UAV Test](https://github.com/windchaser365/RaspyUav/blob/master/docs/img/IMG_20170506_125753_500.jpg)](https://youtu.be/0erusrj6qt0 "First Raspy UAV Test")