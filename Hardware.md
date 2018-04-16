## Overview 
A video can be found [here](https://www.youtube.com/watch?v=fy5k9e4pu6c). Showing how the pulley system would work with a set of curtains. 
A 3V motor was used which is not powerful enough to move actual curtains, so a piece of paper was used to simulate them. 
The video shows how the sensors stop the motor from in real-time. 

The PCB layouts were designed in [Eagle](https://www.autodesk.com/products/eagle/overview) as the components used could be found in their extensive libraries, and is therefore more accessible for other users. 

## Motor Control: 

The motor PCB board was designed in eagle can be found in the hardware folder. The components used: 
* Motor: 719RE380 
* Motor Controller: L293D

It should be noted that the capacitors are used to ensure if the motor stalls the backward current does not damage the motor controller or the raspberry Pi. 

The motor PCB should be controlled using the GPIO pins on the raspberry Pi. 

| Enable        | Forward          | Reverse  | Result |
| ------------- |-------------| -------------| -------------|
| 0| 0 | 0| Off|
| 0|  0 |  1  | Off|
| 0 | 1| 0|Off|
|0 |1 | 1|Off|
| 1| 0 | 0|Off|
| 1|  0 |  1  |Reverse|
| 1 | 1| 0|Forward|
|1 |1 | 1|Off|

## Proximity Sensor
The PCB files for the proximity sensor can be found in the hardware folder. This was designed using eagle. 

The proximity sensor used: APDS-9960 
(Sparksfun also provides a breakout board for this chip) 

The problem with this sensor is the slave address is fixed and therefore if more than one is to be used (which is not designed in the scope of this project currently) a switch should be use. A suggested I2C switch: PCA9543 or a multiplier should be used (TODO). 

The design of this board is based on the information and guidelines provided in the chips data sheet. 

## Light Sensor 
The PCB files for the light sensor can be found in the hardware folder. This was designed using eagle. 


The light sensor: OPT3001DNPT
The design of this board is based on the information and guidelines provided in the chips data sheet. 