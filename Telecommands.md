Telecommands will be the main form of communication between ground segment and space segment. 
To explain the telecommands a pattern will be adopted:
* "aa"   : between double quotes means ascii
* |      : means concatenation
* 0x     : means a number in hexadecimal
* null   : means this is not used, but generally will be substituted with zeros
* send   : what the ground station sends (starting from left to right)
* receive: the answer of the satellite

The FloripaSat will use the NGHam protocol thus leaving the telecommand with the following format, in order:

    6 Bytes - ID
    2 Bytes - Action
    8 Bytes - Arguments
    12 Bytes - Reserved    

**ID:** The identification number of the ground station. Rules are defined by the AMSAT. Example: "PY0EFS".

**Action:** The telecommand itself, the action that the cubesat must do.

**Arguments:** The telecommand can need some arguments, the number of bytes can vary.

**Reserved:** Reserved bytes, for future improvement.

## List of Telecommands:
* **[Telemetry Downlink](https://github.com/floripasat/documentation/wiki/Telecommands#1-telemetry-downlink)**
* **[Ping](https://github.com/floripasat/documentation/wiki/Telecommands#2-ping)**
* **[Shutdown](https://github.com/floripasat/documentation/wiki/Telecommands#3-shutdown)**

---

## 1. Telemetry Downlink

This telecommands allow to downlink any information of the satellite. A single information distributed in time or the whole packets distributed in time (limited by the down link bandwidth). The memory organization and how the packets are stored in the sd card are described at section  Obdh /section.
Along with the ID and action ascii the GS need to specify which information wants, how many packets wants and a time reference. 

The first 2 bytes are the data flags. Each bit correspond to a information of the satellite. The sender must mask which he wants. The following byte specify how many packets he wants. 0x00 mean 0 packet and 0xFF mean 255 packets. The next byte specify the reference. If it will start to read the packets from the first read packed or the last read packet. The last 4 bytes specify the offset. How many packets he will actually start reading. If the sender wants to start to read from the 10th packet at the beginning of the memory he must set the reference byte at the start and put 10 in the offset field.

* Id        : "(Ground station ID)"
* Action    : "dw"
* Arguments :
	* 2 Bytes - flags
	* 1 Bytes - packets count
	* 1 Bytes - reference
	* 4 Bytes - Offset

### Examples

#### Read Systick and Battery Monitor in the last read packet, requested from FloripaSat's ground station:

"PY0EFS" | "dw" | 0x0104 0x00 0x01 0x0000 0x0000 | 0x0000 0x0000 0x0000

* 0x0104     - Systick and battery monitor flags
* 0x00       - Request 1 data packet
* 0x01       - Starting on the newer packets (last write on non-volatile)
* 0x00000000 - 0 packets ago

#### Read 5 packets of all data, starting on the 10º oldest packet, requested from FloripaSat's ground station:

"PY0EFS" | "dw" | 0xFFFF 0x04 0x00 0x0000 0x000A | 0x0000 0x0000 0x0000

* 0xFFFF     - All data flags
* 0x04       - Request 5 data packets
* 0x00       - Starting on the older packets (last write on non-volatile)
* 0x0000000A - Offset 10 packets

[Back To Top](https://github.com/floripasat/documentation/wiki/Telecommands#list-of-telecommands)

---

## 2. Ping

This simply will return the id of the groundstation and a FloripaSat message:

* Id         : "(Ground station ID)"
* Action     : "pg"
* Arguments  :  null

### Example

#### Sending a ping from FloripaSat's ground station

* send : "PY0EFS" | "pg" | 0x0000 0x0000 | 0x0000 0x0000 0x0000
* receive : "Hello from FloripaSat, telecommand received from " | "PY0EFS" 

[Back To Top](https://github.com/floripasat/documentation/wiki/Telecommands#list-of-telecommands)

---
## 3. Shutdown

This will stop any communication of the satellite for 24 hours. It should return the id of the ground station and when he will wake up.

* Id          : "(Ground station ID)"
* Action      : "sd"
* arguments   : null

### Example

#### Sending a shutdown request from FloripaSat's groundstation at 07:20 pm 20/04/2017

* send : "PY0EFS" | "sd" | 0x0000 0x0000 | 0x0000 0x0000 0x0000
* receive : "Shutdown received from " | "PY0EFS" | "." | "Wake up time: " | "07:20pm 20/04/2017".

[Back To Top](https://github.com/floripasat/documentation/wiki/Telecommands#list-of-telecommands)
