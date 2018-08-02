## Requirements OBDH Software

*Legend:*
*- M: Must Have*
*- S: Should Have*
*- C: Could Have*
*- W: Won't have*

### **Table of Contents**

### [*1. Boot*](https://github.com/floripasat/obdh/wiki/Software#boot)

### 1. Boot

<a id="1.1"/> 1.1 The Boot must be the first routine when the OBDH is turned on.

<a id="1.2"/> 1.2 The Boot shall have the following structure, in execution order:

- Setup Hardware.
- Update the reset counter and reset cause.
- Restore the time counter


These structures can be visualized [here](https://github.com/floripasat/obdh/wiki/Software-diagrams).



#### <a id="1.3"/> 1.3 Setup Hardware:

<a id="1.3.1"/>1.3.1 The setup Hardware routine shall be able to configure and incialize all the hardware modules of the OBDH microcontroler.

<a id="1.3.2"/>1.3.2 The setup hardware  shall configure and inicialize the following modules, in sequence :
- Internal Watchdog Timer
- External Watchdog Timer 
- Clock 
- Serial Interface
- ADC Module
- GPIO's 


<a id="1.3.3"/>1.3.3 The internal and external watchdog timer should have the following behavior: [click here](https://github.com/floripasat/obdh/wiki/Software#watchdog-configuration)

<a id="1.3.4"/>1.3.4 The Clock of the system should have the following behavior: [click here](https://github.com/floripasat/obdh/wiki/Software#clocks-configuration)

<a id="1.3.5"/>1.3.5 The Serial interface should have the following behavior: [click here](https://github.com/floripasat/obdh/wiki/Software#serial-interfaces-configuration-i2c-spi-uart)

<a id="1.3.6"/>1.3.6 The ADC module should have the following behavior: [click here](https://github.com/floripasat/obdh/wiki/Software#adc-configuration)

<a id="1.3.7"/>1.3.7 The GPIO must be set as follows: [click here](https://github.com/floripasat/obdh/wiki/Software#other-gpio-configuration) (não completo)

#### <a id="1.4"/> 1.4 Update the reset counter and reset cause

<a id="1.4.1"/> 1.4.1 This block must count the number of times that a reset occurred, and store in the flash memory.

<a id="1.4.2"/> 1.4.2 This block must read from the register [SYSRSTIV](http://processors.wiki.ti.com/images/f/f9/SYSRSTIV_Register_options.png) the cause of the last reset, and store in the flash memory.


#### <a id="1.5"/> 1.5 Restore the time counter

<a id="1.5.1"/> 1.5.1 The OBDH should redeem the last value of the time counter after a reset.

### 2. IMU
 