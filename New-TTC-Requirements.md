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



## TTC  Software Requirements

### **Table of Contents**

### [*4. Beacon*](https://github.com/floripasat/documentation/wiki/New-TTC-Requirements#4-Beacon-4)
### [*5. Initialization\Operation*](https://github.com/floripasat/documentation/wiki/New-TTC-Requirements#5-Initialization\Operation-5)
### [*5. Telemetry*](https://github.com/floripasat/documentation/wiki/New-TTC-Requirements#6-Telemetry-6)


### 4. Beacon 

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

<a id="4.1"/> 4.7 beacon shall transmit data at a baud rate of 1200 bps.
Defined by the team, based on link budget analysis.

<a id="4.1"/> 4.8 The payload from the packets transmitted by the beacon must contain at least the satellite ID 

<a id="4.1"/> 4.9 beacon must be able to receive a 24 hour shutdown command from the OBDH module.

<a id="4.1"/> 4.10 The Downlink transmissions shall be done once at a time (telemetry or beacon)





### 5. Initialization\Operation

<a id="5.1"/> 5.1 The FloripaSat shall have a physical device to inhibit radio frequency (RF) transmission.
Compliance with CDS 3.3.9. 

<a id="5.1"/> 5.2 No CubeSats shall generate or transmit any RF signal from the time of integration into the PPOD through 45 minutes after on-orbit deployment from the P-POD.
Compliance with CDS.

<a id="5.1"/> 5.3 transceiver shall transmit and receive on the frequency of 437,9 Mhz.

<a id="5.1"/> 5.4 shall modulate and demodulate information using GFSK.

<a id="5.1"/> 5.5  transceiver must receive signals from ground stations and demodulate them.

<a id="5.1"/> 5.6 must interface with OBDH, exchanging encoded raw data received or to be transmitted.

<a id="5.1"/> 5.7 must interface with OBDH using the SPI protocol (@2 KHz).
Defined by the team.

<a id="5.1"/> 5.8 radio must modulate raw data received from OBDH using GFSK, prior to transmission, and demodulate received data and forward raw data to OBDH.

<a id="5.1"/> 5.9 transceiver shall transmit and receive data at a baud rate of 2400 bps.

<a id="5.1"/> 5.10 must receive the batteries voltages from the EPS module at every 10 seconds.


<a id="5.1"/> 5.11 PAs (Power amplifiers) must just only be activated during transmissions. When they are not in operation, they must be turned off.


### 6. Telemetry

<a id="6.1"/> 6.1  should responsible to make the communication between the earth (A ground station) and the satellite.


<a id="6.1"/> 6.2 should be bidirectional data link to receive telecommands from the earth and transmit all the requested data.

<a id="6.1"/> 6.3  The Communications module shall be able to receive telecommands and respond to them.


<a id="6.1"/> 6.4 shall have the capability to receive and execute a shutdown telecommand, to cease all
transmissions.






