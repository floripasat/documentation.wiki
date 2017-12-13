![Data Path Diagram](https://github.com/floripasat/documentation/blob/master/images/FloripaSat-Data-Path-Diagram.png "Data Path Diagram")

The image above shows the CubeSat data path. In the following lines each channel/bus will be explained with the following format:

**Bus number or Bus acronym - Bus name**
1. Brief description
2. Communication Protocol (Data Rate / Master / type / frequency of transactions)
3. Additional commentary

BUS 0 - Main I²C bus of the satellite.
1. The main purpose of this bus is to exchange data between the OBDH, EPS and the payloads.
2. It will use I²C, at 100kbps. The OBDH will be the Master and the other modules will be slaves. 
3. 
3.1. OBDH <--> EPS
The OBDH will send the Start Condition every second, the EPS will return 69 Bytes. The bytes sequence is the following (big-endian):
ADC solar panel current - 12 bytes
ADC solar panel voltage - 6 bytes
ADC mppt output voltage - 2 bytes
ADC regulators input voltage - 2 bytes
ADC beacon/eps current - 2 bytes
ADC MSP internal temperature - 2 bytes
Batteries average current - 2 bytes
Batteries monitor temperature - 2 bytes
Batteries voltage - 4 bytes
Batteries current - 2 bytes
Batteries accumulated current - 2 bytes
Batteries monitor protection register - 1 byte
Batteries monitor status register - 1 byte
Batteries monitor cycle counter register - 1 byte
Batteries remaining active absolute capacity register - 2 bytes
Batteries remaining standby absolute capacity register - 2 bytes
Batteries remaining active relative capacity - 1 byte
Batteries remaining standby relative capacity - 1 byte
7 RTDs measurements via ADS1248 - 21 bytes
EPS status - 1 byte

