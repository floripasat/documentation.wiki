## TTC Hardware Requirements


### **Table of Contents**

### [*1. Radio Modules*](https://github.com/floripasat/documentation/wiki/New-TTC-Requirements#1-radio-modules-1)
### [*2. Microcontroller*](https://github.com/floripasat/documentation/wiki/New-TTC-Requirements#2-microcontroller-1)
### [*3. Electrical Characteristics*](https://github.com/floripasat/documentation/wiki/New-TTC-Requirements#3-electrical-characteristics-1)


### 1. Radio Modules

<a id="1.1"/> 1.1 Basic Charactetistics 

<a id="1.1.1"/> 1.1.1 TTC should use a RF Module embedded with amplifier and LNA circuit to increase the output power up to 31 dBm to control beacon and transceiver.

<a id="1.1.2"/> 1.1.2 The sensitivity should have up to -126 dBm.

<a id="1.1.3"/> 1.1.3 The maximum output power shall be +30 dBm.

<a id="1.1.4"/> 1.1.4 Operating Range Temperature shall have -40 ~ +85 °C.

<a id="1.1.5"/> 1.1.5 Should have a working voltage range of 3.3 to 6.5 V and typical is 5 V.

<a id="1.1.6"/> 1.1.6 The Radio Modules shall have GFSK Modulation of feature.

<a id="1.1.7"/> 1.1.7 The antenna output of the radio module should be connected to  the respective connector over a 50 Ω coupled trace.


<a id="1.2"/> 1.2 Beacon 

<a id="1.2.1"/> 1.2.1 Radio Modules shall be capable to have a Baudrate of 1,2 Kbps to beacon.

<a id="1.2.2"/> 1.2.2 Radio Modules shall have 145,9 Mhz to operate the beacon. 


<a id="1.3"/> 1.3 Transceiver

<a id="1.3.1 "/> 1.3.1 Radio Modules shall be capable to have a Baudrate of 2,4 kbps to transceiver.

<a id="1.x.2"/> 1.x.2 Radio Modules shall have 437,9 Mhz to eperate the Transceiver. 



### 2. Microcontroller

<a id="2.1"/> 2.1 The Microcontroller should follow [this requirements](https://github.com/floripasat/documentation/wiki/New-EPS-Requirements#-10-microcontroller).


### 3. Electrical Characteristics

<a id="3.1"/> 3.1 The telemetry module should operate at 5V and 500 mA.

<a id="3.2"/> 3.2 The beacon radio module should operate at 5V and 500 mA.

<a id="3.3"/> 3.3 TTC should be connected to EPS and anothers modules using PC104 and follow [this requirement](https://github.com/floripasat/documentation/wiki/New-EPS-Requirements#-123-pc104-connector).



## Requirements TTC Software

### **Table of Contents**

### [*4. Beacon *](https://github.com/floripasat/documentation/wiki/New-TTC-Requirements#4-Beacon-4)


### <a id="4"/> 4. Beacon 

<a id="4.1"/> 4.1 beacon shall transmit on the frequency of 145,9 Mhz.
Defined by the team, based on available spectrum allocation to Amateur communication.

<a id="4.1"/> 4.2 Beacon must transmit periodic beacon messages at an interval of 10 seconds, except when in hibernation or shutdown mode.
Allows ground stations to track and receive satellite data even if telecommand was not sent to the satellite.

<a id="4.1"/> 4.3 beacon shall transmit packets using the NGHam and AX.25 protocols.
Defined by the team.

<a id="4.1"/> 4.4 A same beacon packet must be transmitted in both NGHam and AX.25 protocols.
Defined by the team.

<a id="4.1"/> 4.5 Between the beacon packets transmissions, the beacon MCU and radio must operate in low power mode, to save energy. Defined by the team.

<a id="4.1"/> 4.6 All the beacon critical data, like time control and antenna deployment status, must be stored in a non-volatile memory.
Defined by the team.
