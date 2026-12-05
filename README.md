# ECE 528/L - Robotics and Embedded Systems with Lab
**CSU Northridge**

**Department of Electrical and Computer Engineering**

## Light Detection (I2C)
The Light Detection (I2C) lab interfaces with the following:
* Pololu Gearmotor with Encoder - [Product Link](https://www.pololu.com/product/3675)
* OPT3001 Ambient Light Sensor - TI BP-BASSENSORSMKII BoosterPack - [Product Link](https://www.ti.com/tool/BP-BASSENSORSMKII)

## Overview
In this lab, the OPT3001 ambient light sensor on the TI BP-BASSENSORSMKII BoosterPack was integrated with the TI-RSLK MAX robot to control its motors based on measured light intensity. The eUSCI_B1 module of the MSP432 was configured in I2C master mode with a 400 kHz SCL clock sourced from the 12 MHz SMCLK. Using this base driver, a driver for the OPT3001 was written to configure the sensor and read its result register, which reports light intensity directly in lux. The measured lux was printed over UART to a serial terminal, and the I2C transactions between the MSP432 and the OPT3001 were observed on an oscilloscope to verify the sensor's 7-bit address (0x44) and the SCL frequency. Finally, the Controller_1 function was improved so that the speed of the motors scales with light intensity.
## Components Used
| Components Used | Quantity    | Manufacturer 
| -------------   | ----------- | -----------
| MSP432 Launchpad  | 1 | Texas Instruments
| USB-A to Micro-USB Cable  | 1 | N/A
| TI-RSLK MAX Chassis   | 1 | Pololu
| BP-BASSENSORSMKII BoosterPack  | 1 | Texas Instruments
| Oscilloscope Probes  | 3 | N/A

## Prelab

## Analysis and Results  
### Task
The Controller_1 function was modified to increase the speed of the motors as the light intensity increased. The maximum lux value recorded was 83865.6, but for practical reasons, a maximum lux threshold of 60000 was used to make it easier to reach the maximum duty cycle of 70%. If the measured lux was below 5000, the motors stop. If the lux reached or exceeded 60000, the motors would operate at a 70% duty cycle. For the lux values between those thresholds, the motor duty cycle was calculated to increase from a minimum of 25% to a maximum of 70%. To do this, the difference between the measured lux and the minimum threshold of 5000 was divided by the total lux range of 55000. This proportion was then multiplied by the difference between the minimum and maximum duty cycle values (45%) and added to the minimum duty cycle of 25%. The duty cycle increases proportionally with the measured lux.

Insert video demo here

## Known Issues or Limitations  
There are no known current issues or limitations.  

## Author Contribution
Anna  


Mario  

  
## References
ECE 528/L Lab 5 - Light Detection.
