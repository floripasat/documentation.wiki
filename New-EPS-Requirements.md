## EPS Hardware Requirements

*Legend:*
*- M: Must Have*
*- S: Should Have*
*- C: Could Have*
*- W: Won't have*

### **Table of Contents**

### [*1. Batteries Charge Board*](https://github.com/floripasat/documentation/wiki/New-EPS-Requirements#1-batteries-charge-board-1)

### [*2. Batteries Board*](https://github.com/floripasat/documentation/wiki/New-EPS-Requirements#2-batteries-board-1)

### [*3. Solar Panel*](https://github.com/floripasat/documentation/wiki/New-EPS-Requirements#3-solar-panel-1)

### [*4. Kill Switches*](https://github.com/floripasat/documentation/wiki/New-EPS-Requirements#4-kill-switches-1)

### [*5. Voltage Regulators*](https://github.com/floripasat/documentation/wiki/New-EPS-Requirements#-5-voltage-regulators)

### [*6. Boost Converters*](https://github.com/floripasat/documentation/wiki/New-EPS-Requirements#-6-boost-converters)

### [*7. Power Buses*](https://github.com/floripasat/documentation/wiki/New-EPS-Requirements#-7-power-buses)

### [*8. Heater Control Circuits*](https://github.com/floripasat/documentation/wiki/New-EPS-Requirements#-8-heater-control-circuits)

### [*9. Batteries Control Circuit*](https://github.com/floripasat/documentation/wiki/New-EPS-Requirements#-9-batteries-control-circuit)

### [*10. Microcontroller*](https://github.com/floripasat/documentation/wiki/New-EPS-Requirements#-10-microcontroller)

### [*11. Measurement-circuit*](https://github.com/floripasat/documentation/wiki/New-EPS-Requirements#-11-measurement-circuit)

### [*12. Connectors*](https://github.com/floripasat/documentation/wiki/New-EPS-Requirements#-12-connectors)

### 1. Batteries Charger

<a id="1.1"/> 1.1 Its necessary use a external board to charge the batteries before the flight. [M][I]

<a id="1.2"/> 1.2 The EPS shall have an external connector to charge the batteries that support 3 A and shall have pins redundancy.The connector shall have 2 pins for ground power and 2 pins for Vcharging_batteries  .[M][I][R]

<a id="1.3"/> 1.3 Its necessary charging safely and using charging methods for lithium-ion batteries.[M][T]


<a id="1.4"/> 1.4  Charging method for lithium-ion batteries shall have three stage:[M][A][T]

* When batteries voltage are under 5.6 -6 V shall have use "a conditioning" stage. The  batteries are charged with a 0.1C current limit until it reach 6V.

* CC stage: The batteries are connected to a current-limited power supply, limited to 0.5C - 0.7C, until the cells voltage reach 8.2V.
* CV stage: When the batteries reach 8.4V.  The charger shall acts as a voltage limited power supply. The batteries voltage remain at 8.4V while the charge current drops gradually until charge current is between 0.03C and 0.1C of the labeled capacity.

<a id="1.5"/> 1.5 The board to charger should have battery conditioning, temperature monitoring, charge termination, charge-status indication, and AutoComp charge-rate compensation with this charger parameters: [this table](https://github.com/floripasat/eps/wiki/External-Hardware#batteries-charger). [C][A]


[Back to Top](https://github.com/floripasat/documentation/wiki/New-EPS-Requirements)

### 2. Batteries Board

#### <a id="2.1"/> 2.1 Interface

<a id="2.1.1"/> 2.1.1 The energy should stored in two rechargeable lithium-ion batteries connected in series. [S][I][A]

<a id="2.1.2"/> 2.1.2 The batteries must be cylindrical of 18650 size.

<a id="2.1.3"/> 2.1.3  The batteries shall fixed on a auxiliary board called battery board. [M][I][A]

<a id="2.1.4"/> 2.1.4 The batteries shall connected to the EPS PCB in three connections; Batteries positive voltage, batteries negative voltage and Batteries middle connection. The connector shall be a power header, shall support until 6 A and shall have pins redundancy. [C][I][R].


#### <a id="2.2"/> 2.2 Electrical Characteristics

<a id="2.2.1"/> 2.2.1 The batteries shall a nominal voltage of 3.78 V for each one (7.56 V ±200 mV for both)

<a id="2.2.2"/> 2.2.2 The batteries shall a minimum capacity of 2850mAh ± 200mAh.

<a id="2.2.3"/> 2.2.3 The batteries shall have a  nominal capacity of 2950mAh (1C)

<a id="2.2.4"/> 2.2.4. Batteries charging method must be: CC-CV (constant voltage with limited current)

<a id="2.2.5"/> 2.2.5 The Power Header must have a maximum charge current of 2950 mA.

<a id="2.2.6"/> 2.2.6 The Power Header must have a maximum discharge current of 5900 mA.

<a id="2.2.7"/> 2.2.7 The batteries board shall connect two batteries in series and should supply up to 25 Wh.

<a id="2.2.8"/> 2.2.8 The EPS shall have a cut-off protection when a battery cell reaches 2.75 V or less.

<a id="2.2.9"/> 2.2.9 The batteries shall present a voltage difference of no higher than 25 mV before the series connection.

<a id="2.2.10"/> 2.2.10 The operating temperature range of the batteries should be : 
* Charge : 0 to 45℃ 

* Discharge: -20 to 50℃

<a id="2.2.11"/> 2.2.11 The system shall have energy levels to provide power to the satellite subsystem according  to this level.


#### <a id="2.3"/> 2.3 Mechanical Characteristics

<a id="2.3.1"/> 2.3.1 The batteries board shall have four holes 3.5mm size to fix EPS board with screws and isolators.

<a id="2.3.2"/> 2.3.2 The batteries shall be soldered in the batteries board by a 18650 battery holder.

<a id="2.3.3"/> 2.3.3 The battery holder should hold the batteries when have vibration on the satellite  defined in the section 2.4.1 of [this Handbook](http://aerospacebiz.jaxa.jp/wp-content/uploads/2016/07/jem_handbook_eng.pdf#%5B%7B%22num%22%3A48%2C%22gen%22%3A0%7D%2C%7B%22name%22%3A%22XYZ%22%7D%2C82%2C662%2C0%5D).

<a id="2.3.4"/> 2.3.4 A mechanical holder shall placed over the batteries and screwed to the board.


[Back to Top](https://github.com/floripasat/documentation/wiki/New-EPS-Requirements)

### 3. Solar Panel

#### <a id="3.1"/> 3.1 Interface

<a id="3.1.1"/> 3.1.1 The satellite shall six solar panels for nano-satellite with integrated coarse sun sensor, temperature sensor magnetorquer and thermistor  as primary source of energy.

<a id="3.1.2"/> 3.1.2 The solar panels shall connected two-by-two in parallel.

<a id="3.1.3"/> 3.1.3 Solar Panels should connected to EPS board using 4-pin Molex Picoblade connectors and connected as shown below:

-	Pin 1: PGND (Power Ground) 
-	Pin 2: PGND (Power Ground) 
-	Pin 3: Panel+ (Solar panel positive connection) 
-	Pin 4: Panel+ (Solar panel positive connection) 

<a id="3.1.4"/> 3.1.4 Each solar panel could have two solar cells connected in series.

#### <a id="3.2"/> 3.2 Electrical Characteristics

<a id="3.2.1"/> 3.2.1 Solar panels should be at least 29.8% efficient.

<a id="3.2.2"/> 3.2.2 Optimal voltage should be 4.8 V ± 150 mV.

<a id="3.2.3"/> 3.2.3 The current at optimal voltage should be 500 mA ± 50 mA.

<a id="3.2.4"/> 3.2.4 Maximum power should be 2335 mW ±  65 mW.

<a id="3.2.5"/> 3.2.5 Solar panels should have the operation temperature between -40ºC and +85ºC.

<a id="3.2.6"/> 3.2.6 At Spectrum, AMO WRC should be minimum of 1367 W/m².

<a id="3.2.7"/> 3.2.7 The EPS shall control the solar panels in order to keep the energy harvested within 95% of the maximum capability of the panel for all irradiance intensities.

<a id="3.2.8"/> 3.2.8 The EPS shall have a step-up converter to charge the batteries from the solar panels with at least 75% of efficiency.

<a id="3.2.9"/> 3.2.9 The step-up converter output shall have a voltage adaptation system for measurements with an error of no more than 1.5%.
Defined by the team.

<a id="3.2.10"/> 3.2.10 The step-up converter output shall be measured by the EPS microcontroller with an error of no more than 1.5%

<a id="3.2.11"/> 3.2.11 Three of six solar panels should have magnetorquers each one will pull a maximum of 100 mA totalizing 300 mA.

<a id="3.2.12"/> 3.2.12 EPS shall have an independent circuit to control the step-up converter to charge the batteries from the solar panels in case the microcontroller fails ([Requirement 10.2](https://github.com/floripasat/documentation/wiki/New-EPS-Requirements10.2)). The frequency of the PWM signal generated should be 500 kHz ± 5% and the duty cycle 58% ± 5%

#### <a id="3.3"/> 3.3 Mechanical Characteristics

<a id="3.3.1"/> 3.3.1 The width can't exceed 98 cm even the height 98 cm.

<a id="3.3.2"/> 3.3.2 The minimum effective cell area shall be 60.36 m².

<a id="3.3.3"/> 3.3.3 Solar panels shall be fixed in structure using 4 screws per solar panel.

[Back to Top](https://github.com/floripasat/documentation/wiki/New-EPS-Requirements)

### 4. Kill Switches

<a id="4.1"/> 4.1 Should have two kill switches to separate the solar panels and the batteries from the load during preflight and launch.

<a id="4.2"/> 4.2 Each one of kill switch use P-Channel Mosfet in parallel as a redundancy.
 
<a id="4.3"/> 4.3 Kill Switch should be connected to the EPS board using 6-pin Molex Picoblade connectors and connected as shown below:
 
- Pin 1: Common_Kill_Switch (Mosfet gate connection)
- Pin 2: Common_Kill_Switch (Mosfet gate connection)
- Pin 3: NO kill switch (+Vbat connection)
- Pin 4: NO kill switch (+Vbat connection)
- Pin 5: NC kill switch (PGND pull-down connection)
- Pin 6: NC kill switch (PGND pull-down connection)


<a id="4.4"/> 4.4 Remove Before Flight

<a id="4.4.1"/> 4.4.1 The RBF pin shall cut all power to the satellite once it is inserted into the satellite.

[Back to Top](https://github.com/floripasat/documentation/wiki/New-EPS-Requirements)

### <a id="5"/> 5. Voltage Regulators

#### <a id="5.1"/> 5.1 Beacon MCU and Antenna deployment system:

<a id="5.1.1"/> 5.1.1 The output voltage should be 3.3 V and the current should be 2 A (3 A Peak).

<a id="5.1.2"/> 5.1.2 This regulators should be always on.

<a id="5.1.3"/> 5.1.3 The input voltage shall be between 5.5 V and 36 V.

<a id="5.1.4"/> 5.1.4 This regulators shall a system Protected by Over Current Limiting, Over Voltage Protection, and Thermal Shutdown.

<a id="5.1.5"/> 5.1.5 This regulators shall be a high-performance voltage error amplifier.

<a id="5.1.6"/> 5.1.6 Could have a internal Compensation minimizes external parts count.

<a id="5.1.7"/> 5.1.7 The regulators should have a operating junction temperature range of -40ºC and +125ºC.

#### <a id="5.2"/> 5.2 Payload

<a id="5.2.1"/> 5.2.1 The output voltage should be 5 V and the current should be 3 A (4 A Peak).

<a id="5.2.2"/> 5.2.2 This regulator should be enabled or disabled by EPS.

<a id="5.2.3"/> 5.2.3 Should follow this requirements: [5.1.3](https://github.com/floripasat/documentation/wiki/New-EPS-Requirements5.1.3), [5.1.4](https://github.com/floripasat/documentation/wiki/New-EPS-Requirements5.1.4), [5.1.5](https://github.com/floripasat/documentation/wiki/New-EPS-Requirements5.1.5), [5.1.6](https://github.com/floripasat/documentation/wiki/New-EPS-Requirements5.1.6) and [5.1.7](https://github.com/floripasat/documentation/wiki/New-EPS-Requirements5.1.7).

#### <a id="5.3"/> 5.3 OBDH and the main radio

<a id="5.3.1"/> 5.3.1 The output voltage should be 3.3 V and the current should be 1 A (1.2 A Peak).

<a id="5.3.2"/> 5.3.2 This regulators should be enabled or disabled by EPS.

<a id="5.3.3"/> 5.3.3 Should follow this requirements: [5.1.3](https://github.com/floripasat/documentation/wiki/New-EPS-Requirements5.1.3), [5.1.4](https://github.com/floripasat/documentation/wiki/New-EPS-Requirements5.1.4), [5.1.5](https://github.com/floripasat/documentation/wiki/New-EPS-Requirements5.1.5), [5.1.6](https://github.com/floripasat/documentation/wiki/New-EPS-Requirements5.1.6) and [5.1.7](https://github.com/floripasat/documentation/wiki/New-EPS-Requirements5.1.7).

#### <a id="5.4"/> 5.4 Power Amplifiers

<a id="5.4.1"/> 5.4.1 The output voltage should be 5 V and the current should be 5 A (6 A Peak).

<a id="5.4.2"/> 5.4.2 This regulators should be enabled or disabled by EPS.

<a id="5.4.3"/> 5.4.3 Should follow this requirements: [5.1.3](https://github.com/floripasat/documentation/wiki/New-EPS-Requirements5.1.3), [5.1.4](https://github.com/floripasat/documentation/wiki/New-EPS-Requirements5.1.4), [5.1.5](https://github.com/floripasat/documentation/wiki/New-EPS-Requirements5.1.5), [5.1.6](https://github.com/floripasat/documentation/wiki/New-EPS-Requirements5.1.6) and [5.1.7](https://github.com/floripasat/documentation/wiki/New-EPS-Requirements5.1.7).

<a id="5.4.4"/> 5.4.4  The Beacon MCU should controls its PA regulator enable/disable function and the OBDH MCU should controls the main radio PA regulator enable/disable function.



[Back to Top](https://github.com/floripasat/documentation/wiki/New-EPS-Requirements)




### <a id="6"/> 6. Boost Converters

<a id="6.1"/> 6.1 The system shall have three units, each one for each couple of solar panels.

<a id="6.2"/> 6.2 The output should be the same for all converters.

<a id="6.3"/> 6.3 Each boost should have a TrenchFET Power MOSFET, N channel, as the switch and this Mosfet should be controlled by a PWM signal generated by the MCU at a frequency of 500 kHz.

<a id="6.4"/> 6.4 To redundancy, the PCB could have a timer to generate a fixed PWM for the MPPT circuit.

[Back to Top](https://github.com/floripasat/documentation/wiki/New-EPS-Requirements)

### <a id="7"/> 7. Power Buses

<a id="7.1"/> 7.1 The EPS shall have 7 power buses as shows below:

*	Main power bus (batteries voltage ± 200 mV/3A);
*	EPS/Beacon (3V3 ± 200 mV/2A);
*	PA Transceiver Radio (3V3 ± 200 mV/5A);
*	PA Beacon (3V3 ± 200 mV/5A);
*	Antenna Module (3V3 ± 200 mV/2A);
*	OBDH/Transceiver radio/solar panel sensors (3V3 ± 200 mV/1A);
*	RUSH (5V ± 200 mV/3A).

### <a id="8"/> 8. Heater Control Circuits

<a id="8.1"/> 8.1 Should have a system to control the batteries temperature within ± 2 ºC steady state error from the set point.

<a id="8.2"/> 8.2 EPS shall guarantee that the batteries will operate under appropriate temperature conditions (between 0°C and 45°C ).


<a id="8.3"/> 8.3 Should have a driver with a PWM frequency of 50 kHz and controlled by MOSFETs and the drivers’ mean output voltage must not differ by more than 5% of the desired value.

<a id="8.4"/> 8.4 Should have four resistance temperature detectors (RTDs) with 1000 OH and the temperature range of -60ºC and +200ºC.

<a id="8.5"/> 8.5 Should have a 24-bit analog-to-digital (ADC) to convert the voltage to digital and sent do MCU via SPI protocol.

<a id="8.6"/> 8.6 Shall have two heaters and each should be connected to a battery.

<a id="8.7"/> 8.7 Should connected to the EPS Board via the 8-pin Header Pico-Blade.

<a id="8.8"/> 8.8 Heaters should be connected to EPS board using 8-pin Header Picoblade connectors and connected as shown below:

- Pin 1 and Pin 2: Vmain_powe(Heater 1 positive connection)
- Pin 3 and Pin 4: Heater1 (Heater 1 negative connection) 
- Pin 5 and Pin 6: Vmain_powe(Heater 2 positive connection)
- Pin 7 and Pin 8: Heater2 (Heater 2 negative connection)

[Back to Top](https://github.com/floripasat/documentation/wiki/New-EPS-Requirements)


### <a id="9"/> 9. Batteries Control Circuit

<a id="9.1"/> 9.1 Chip

<a id="9.1.1"/> 9.1.1 The batteries should be controlled by a chip that measures many parameters and sends them to the EPS-MCU via one-wire protocol.

<a id="9.1.2"/> 9.1.2 Should have protection against: short-circuits, overvoltage and undervoltage.

<a id="9.1.3"/> 9.1.3 The batteries monitoring chip shall measure:

*	batteries individual voltage (±5% error);
*	batteries charging current (±5% error);
*	batteries discharging current (±5% error);
*	batteries average current (±5% error);
*	batteries accumulated current (±5% error);
*	EPS temperature (±2°C error);
*	number of charge/discharge cycles of the batteries (0% error).

<a id="9.2"/> 9.2 Protection

<a id="9.2.1"/> 9.2.1 EPS Shall have batteries undervoltage protection case the batteries voltage is under 5.4 V ±10 %. 

<a id="9.2.2"/> 9.2.2 EPS Shall have batteries overcurrent voltage case the batteries is over 3.3A ±5 %.

<a id="9.2.3"/> 9.2.3 EPS shall be able to cut off the power delivering to all subsystems (excepting itself and the beacon transmitter) in case of critical low batteries state of charge scenarios.



[Back to Top](https://github.com/floripasat/documentation/wiki/New-EPS-Requirements)


### <a id="10"/> 10. Microcontroller

<a id="10.1"/> 10.1 The follow items shows the requirements of the microcontroller:
* Low Power 16-Bit RISC CPU
* A SRAM Memory of 64 + 2 KB
* A Flash Memory of 512 KB
* Ultra-Low-Power Consumption
* Low Suplly Voltage Range: 3.6 V to 1.8 V
* Full-Speed Universal Serial Bus
* Four 16-bit timers With 3, 5, or 7 Capture/Compare Registers
* A 12 Bit Analog to Digital Converter (ADC)
* Two 12 Bit Digital to Analog Converters (DACs)
* Six Universal Serial communication Interface (USCIs)
* A Real-Time Clock (RTC) Module With Supply Voltage Backup Switch
* Six-Channel Internal DMA
* Up to 74 I/O pins
* A very compact SMD Tuning Fork external Crystal with a frequency of 32.768 kHz and -40ºC and +125ºC operating temperature.
* A Crystal unit for automotive electronics with a frequency of 32 MHz and -40ºC and +125ºC operating temperature.
* A Chip with low-noise, low-drift, very high precision-voltage reference with a maximum of 3ppm/ºC of temperature drift, and a maximum 0.05% of accuracy to generate 2.5 V reference.

<a id="10.2"/> 10.2 The EPS microcontroller shall provide PWM signals to control the step-up converter. The period of the signals must be 2 us ± 5%. The duty cycles must not differ from the desired value by more than 5%.

[Back to Top](https://github.com/floripasat/documentation/wiki/New-EPS-Requirements)

### <a id="11"/> 11. Measurement Circuit

#### <a id="11.1"/> 11.1 Solar Panel Current 

<a id="11.1.1"/> 11.1.1 Should use a high-precision, low-voltage, high-side current-sense amplifier with current output proportional to the differential input voltage. 

<a id="11.1.2"/> 11.1.2 Should use:
* RSense: 50 mΩ (0.5%)
* Rout: 3.3 kΩ 
* Gain: 25uA/mV

<a id="11.1.3"/> 11.1.3 Every solar panel current from EPS shall be measured individually by a current sensor, with an error of no more than 1.5%.

#### <a id="11.2"/> 11.2 Solar Panel Voltage

<a id="11.2.1"/> 11.2.1  Should use a single and dual CMOS operational amplifiers, respectively, with low-voltage, low-power, and rail-to-rail output swing capabilities.

<a id="11.2.2"/> 11.2.2 Should use:

* R1: 93.1 kΩ
* R2: 100 kΩ 

<a id="11.2.3"/> 11.2.3 Every solar panel pair shall have a voltage adaptation system for measurements with an error of no more than 1.5%.

<a id="11.2.4"/> 11.2.4 Every solar panel pair adapted voltage from EPS shall be measured by the EPS microcontroller, with an error of no more than 1.5%.


#### <a id="11.3"/> 11.3 EPS-Beacon Current

<a id="11.3.1"/> 11.3.1 Should use a high-precision, low-voltage, high-side current-sense amplifier with current output proportional to the differential input voltage. 

<a id="11.3.2"/> 11.3.2 Should use:

* RSense: 75 mΩ (0.5%)
* Rout: 4.02 kΩ 
* Gain: 25uA/mV


#### <a id="11.4"/> 11.4 Boost Output Voltage
11.4.1
<a id="11.4.1"/> 11.4.1  Should use a single and dual CMOS operational amplifiers, respectively, with low-voltage, low-power, and rail-to-rail output swing capabilities.

<a id="11.4.2"/> 11.4.2 Should use:

* R1: 300 kΩ
* R2: 100 kΩ 


#### <a id="11.5"/> 11.5 Main Power Bus Voltage 

<a id="11.4.1"/> 11.4.1 Should be similar than [Boos Output Voltage](https://github.com/floripasat/documentation/wiki/New-EPS-Requirements11.4.1)

<a id="11.4.2"/> 11.4.2 The main power bus shall have a voltage adaptation system for measurements with an error of no more than 1.5%.


<a id="11.4.3"/> 11.4.3 The main power bus voltage shall be measured by the EPS microcontroller with an error of no more than 1.5%.

[Back to Top](https://github.com/floripasat/documentation/wiki/New-EPS-Requirements)

### <a id="12"/> 12. Connectors

#### <a id="12.1"/> 12.1 Remove Before Flight Connector

<a id="12.1.1"/> 12.1.1 The sattelite should use a Remove Before Flight using 4-pin Header Picoblade connectors and connected as shown below:
 
- Pin 1: +RBF (Connected to +Vbat)
- Pin 2: +RBF (Connected to +Vbat)
- Pin 3: -RBF (Connected to mosfet gate)
- Pin 4: -RBF (Connected to mosfet gate)


#### <a id="12.2"/> 12.2 RTD Connectors

<a id="12.2.1"/> 12.2.1 The sattelite should use a RTD1 using 8-pin Header Picoblade connectors and connected as shown below:

- Pin 1: RTD6 (RTD6 positive connection)
- Pin 2: RTD common (RTD negative connection)
- Pin 3: RTD2 (RTD2 positive connection)
- Pin 4: RTD common (RTD negative connection)
- Pin 5: RTD3 (RTD3 positive connection)
- Pin 6: RTD common (RTD negative connection)
- Pin 7: NTC (Batteries charger NTC connection)
- Pin 8: RTD common (RTD negative connection)


<a id="12.2.2"/> 12.2.2 The sattelite should use a RTD2 using 8-pin Header Picoblade connectors and connected as shown below:

- Pin 1: RTD0 (RTD0 positive connection)
- Pin 2: RTD common (RTD negative connection)
- Pin 3: RTD1 (RTD1 positive connection)
- Pin 4: RTD common (RTD negative connection)
- Pin 5: RTD4 (RTD4 positive connection)
- Pin 6: RTD common (RTD negative connection)
- Pin 7: RTD5 (RTD5 positive connection)
- Pin 8: RTD common (RTD negative connection)


#### <a id="12.3"/> 12.3 PC104 Connector

<a id="12.3.1"/> 12.3.1 The satellite should use a PC104 connector to connect to other boards and connected as shown below:


#### H1 (internal)
- Pin 1: GND
- Pin 2: GND
- Pin 3: GND
- Pin 4: GND
- Pin 10: Beacon PA regulator enable
- Pin 12: Main Radio PA regulator enable 
- Pin 29: GND
- Pin 30: GND
- Pin 31: GND
- Pin 32: GND
- Pin 41: BUS0 SDA
- Pin 43: BUS0 SCL 
- Pin 45: OBDH regulator output 
- Pin 46: OBDH regulator output
- Pin 47: Payload regulator output
- Pin 48: Payload regulator output 
- Pin 49: Main radio PA regulator output
- Pin 50: Main radio PA regulator output 
- Pin 51: Beacon PA regulator output 
- Pin 52: Beacon PA regulator output

#### H2 (external)

- Pin 1: GND
- Pin 2: GND
- Pin 3: GND
- Pin 4: GND
- Pin 5: BUS6
- Pin 25: Payload regulator output 
- Pin 26: Payload regulator output 
- Pin 27: EPS-Beacon regulator output 
- Pin 28: EPS-Beacon regulator output 
- Pin 29: GND
- Pin 30: GND
- Pin 31: GND
- Pin 32: GND
- Pin 35: Antenna regulator output
- Pin 36: Antenna regulator output  
- Pin 45: Main power bus 
- Pin 46: Main power bus 

[Back to Top](https://github.com/floripasat/documentation/wiki/New-EPS-Requirements)

## EPS Software Requirements

### [*13. Solar Panels Voltages Measurements*](https://github.com/floripasat/documentation/wiki/New-EPS-Requirements#-13-solar-panels-voltages-measurements)

### [*14. Solar Panels Current Measurements*](https://github.com/floripasat/documentation/wiki/New-EPS-Requirements#-14-solar-panels-current-measurements)

### [*15. MCU Internal Temperature Measurement*](https://github.com/floripasat/documentation/wiki/New-EPS-Requirements#-15-mcu-internal-temperature-measurement)

### [*16. EPS-Beacon Current Measurement*](https://github.com/floripasat/documentation/wiki/New-EPS-Requirements#-16-eps-beacon-current-measurement)

### [*17. Main Bus Voltage Measurement*](https://github.com/floripasat/documentation/wiki/New-EPS-Requirements#17-main-bus-voltage-measurement)

### [*18. Solar Panels Boosts Output Voltage Measurement*](https://github.com/floripasat/documentation/wiki/New-EPS-Requirements#-18-solar-panels-boosts-output-voltage-measurement)

### [*19. Regulators Actuation*](https://github.com/floripasat/documentation/wiki/New-EPS-Requirements#-19-regulators-actuation)

### [*20. Solar Panels Measurements Mean Calculation*](https://github.com/floripasat/documentation/wiki/New-EPS-Requirements#-20-solar-panels-measurements-mean-calculation)

### [*21. Energy Level Algorithm Execution*](https://github.com/floripasat/documentation/wiki/New-EPS-Requirements#-21-energy-level-algorithm-execution)

### [*22. Send data to Beacon*](https://github.com/floripasat/documentation/wiki/New-EPS-Requirements#-22-send-data-to-beacon)

### [*23. Send data to OBDH*](https://github.com/floripasat/documentation/wiki/New-EPS-Requirements#-23-send-data-to-obdh)

### [*24. Batteries Temperature Control Algorithm Execution*](https://github.com/floripasat/documentation/wiki/New-EPS-Requirements#-24-batteries-temperature-control-algorithm-execution)

### [*25. MPPT Algorithm Execution*](https://github.com/floripasat/documentation/wiki/New-EPS-Requirements#-25-mppt-algorithm-execution)


### <a id="13"/> 13. Solar Panels Voltages Measurements

<a id="13.1"/> 13.1 The EPS MCU shall read from the internal ADC module, the voltage provided by solar panels.

<a id="13.2"/> 13.2 This read shall happen every 100 milliseconds.

[Back to Top](https://github.com/floripasat/documentation/wiki/New-EPS-Requirements)

### <a id="14"/> 14. Solar Panels Current Measurements

<a id="14.1"/> 14.1 The EPS MCU shall read from the internal ADC module, the current provided by solar panels.

<a id="14.2"/> 14.2 This read shall happen every 100 milliseconds.

[Back to Top](https://github.com/floripasat/documentation/wiki/New-EPS-Requirements)

### <a id="15"/> 15. MCU Internal Temperature Measurement

<a id="15.1"/> 15.1 The EPS MCU shall read from the internal ADC module, the  temperature  provided by the MCU internal temperature sensor

<a id="15.2"/> 15.2 This read shall happen every 1 second. 

[Back to Top](https://github.com/floripasat/documentation/wiki/New-EPS-Requirements)

### <a id="16"/> 16. EPS-Beacon Current Measurement

<a id="16.1"/> 16.1 The EPS MCU shall read from internal ADC module, the voltage proportional to the EPS-Beacon regulator output current.

<a id="16.2"/> 16.2 This read shall happen every 1 second.
 
[Back to Top](https://github.com/floripasat/documentation/wiki/New-EPS-Requirements)

### <a id="17"/> 17. Main Bus Voltage Measurement

<a id="17.1"/> 17.1 The EPS MCU shall read from internal ADC module, the voltage provided by the Main Bus Voltage.

<a id="17.2"/> 17.2 This read shall happen every 1 second.
 
[Back to Top](https://github.com/floripasat/documentation/wiki/New-EPS-Requirements)

### <a id="18"/> 18. Solar Panels Boosts Output Voltage Measurement

<a id="18.1"/> 18.1 The EPS MCU shall read from internal ADC module, the voltage provided by the Solar Panels Boosts.

<a id="18.2"/> 18.2 This read shall happen every 1 second.
 
[Back to Top](https://github.com/floripasat/documentation/wiki/New-EPS-Requirements)

### <a id="19"/> 19. Regulators Actuation

<a id="19.1"/> 19.1 The EPS MCU must be able to activate and deactivate the OBDH regulator through the pin P1.2.

<a id="19.2"/> 19.2 The EPS MCU must be able to activate and deactivate the payload regulator through the pin P1.3.
 
[Back to Top](https://github.com/floripasat/documentation/wiki/New-EPS-Requirements)

### <a id="11"/> 20. Solar Panels Measurements Mean Calculation

<a id="20.1"/> 20.1 The EPS MCU shall calculate every 1 second, the mean of the voltage of the solar panels, with a sample of 10 values.

<a id="20.2"/> 20.2 The EPS MCU shall calculate every 1 second, the mean of the solar panels current, with a sample of 10 values.
 
[Back to Top](https://github.com/floripasat/documentation/wiki/New-EPS-Requirements)

### <a id="21"/> 21. Energy Level Algorithm Execution

<a id="21.1"/> 21.1 The EPS MCU shall have an algorithm to control the power consumption of the satellite on different levels of battery charge.

<a id="21.2"/> 21.2 The Energy Level Algorithm must have five levels of energy. 

When the battery charge is decreasing: 

* Level 1: Above 80% of battery charge; 

* Level 2: Between 80% and 60% of battery charge; 

* Level 3: Between 60% and  40% of battery charge; 

* Level 4: Between 40% and 20% of battery charge; 

* Level 5: Below 20% of battery charge. 

When battery charge is increasing: 

* Level 1: Above 85% of battery charge; 

* Level 2: Between 85% and 65% of battery charge; 

* Level 3: Between 65% and  45% of battery charge; 

* Level 4: Between 45% and 25% of battery charge; 

* Level 5: Below 25% of battery charge. 

<a id="21.3"/> 21.3 The EPS MCU shall have the following behaviors at each level: 

* Level 1: 

  - OBDH Regulator: ON
  - Payload Regulator: ON 

* Level 2: 

  - OBDH Regulator: ON 
  - Payload Regulator: OFF 

* Level 3: 

  - OBDH Regulator: ON 
  - Payload Regulator: OFF 

* Level 4: 

  - OBDH Regulator: ON 
  - Payload Regulator: OFF 

* Level 5: 
  
  -  OBDH Regulator: OFF 
  -  Payload Regulator: OFF 
 
[Back to Top](https://github.com/floripasat/documentation/wiki/New-EPS-Requirements)

### <a id="22"/> 22. Send data to Beacon

<a id="22.1"/> 22.1 The EPS MCU shall send a packet of data to Beacon, every 10 seconds

<a id="22.2"/> 22.2 These data must be packaged from the FSP protocol.

<a id="22.3"/> 22.3 This packet shall have the following structure:

| Position |               Variable               
|:--------:|:------------------------------------:
|    0-1   |           Battery 1 Voltage          
|    2-3   |           Battery 2 Voltage          
|    4-9   |        RTD1 - RTD7 Temperatures      
|   10-11  |    Batteries  Accumulated Current    
|   12-13  |           -Y Panel Current           
|   14-15  |           +X Panel Current           
|   16-17  |           -X Panel Current           
|   18-19  |           +Z Panel Current           
|   20-21  |           -Z Panel Current          
|   22-23  |           +Y Panel Current           
|   24-25  |         -Y/+X Panel Voltage          
|   26-27  |         -X/+Z Panel Voltage          
|   28-29  |         -Z/+Y Panel Voltage          
|    30    |              Energy Level           


 
[Back to Top](https://github.com/floripasat/documentation/wiki/New-EPS-Requirements)

### <a id="23"/> 23. Send data to OBDH

<a id="23.1"/> 23.1 The EPS MCU shall send a packet of data to OBDH, always when the OBDH send a request.

<a id="23.2"/> 23.2 These data must be packaged from the FSP protocol. 

<a id="23.3"/> 23.3 This packet shall have the following structure:


| Position |               Variable              | Position |                    Variable                   |
|:--------:|:-----------------------------------:|:--------:|:---------------------------------------------:|
|    0-1   |           -Y Panel Current          |   28-29  |         Batteries Monitor Temperature         |
|    2-3   |           +X Panel Current          |   30-31  |               Battery 1 Voltage               |
|    4-5   |           -X Panel Current          |   32-33  |               Battery 2 Voltage               |
|    6-7   |           +Z Panel Current          |   34-35  |               Batteries Current               |
|    8-9   |           -Z Panel Current          |   36-37  |         Batteries  Accumulated Current        |
|   10-11  |           +Y Panel Current          |    38    |              Protection Register              |
|   12-13  |         -Y/+X Panel Voltage         |    39    |                Status Register                |
|   14-15  |         -X/+Z Panel Voltage         |    40    |                 Cycle Counter                 |
|   16-17  |         -Z/+Y Panel Voltage         |   41-42  |  Remaining active  absolute capacity register |
|   18-19  | Solar Panels  Boosts Output Voltage |   43-44  | Remaining standby  absolute capacity register |
|   20-21  |        Main Power Bus Voltage       |    45    |  Remaining active  relative capacity register |
|   22-23  |          Beacon-EPS Current         |    46    |  Remaining standby relative capacity register |
|   24-25  |       MCU Internal Temperature      |   47-67  |            RTD1 - RTD7 Temperatures           |
|   26-27  |      Batteries Average  Current     |    68    |                  Energy Level                 |

 

[Back to Top](https://github.com/floripasat/documentation/wiki/New-EPS-Requirements)

### <a id="24"/> 24. Batteries Temperature Control Algorithm Execution

<a id="24.1"/> 24.1 The EPS MCU shall have an algorithm to control the batteries temperatures.

<a id="24.2"/> 24.2 The EPS shall be able to control the FloripaSat's batteries temperature within ±2°C steady state error from the set point. Also, EPS shall guarantee that the batteries will operate under appropriate temperature conditions (between 0°C and 45°C ). 

<a id="24.3"/> 24.3 The EPS shall provide PWM signals to control the battery heating system. The period of the PWM signals must be 20 ms ± 1ms and the duty cycles should not differ from the desired value by more than 1%.
 
[Back to Top](https://github.com/floripasat/documentation/wiki/New-EPS-Requirements)
 
### <a id="25"/> 25. MPPT Algorithm Execution

<a id="25.1"/> 25.1 The EPS microcontroller shall provide PWM signals to control the step-up converter. The period of the signals must be 2 us ± 5%. The duty cycles must not differ from the desired value by more than 5%.

<a id="25.2"/> 25.2 The EPS MCU shall have an algorithm to control the duty cycles of the PWM signal, depending on current and voltage of the solar panels to have the maximum power point.
 
[Back to Top](https://github.com/floripasat/documentation/wiki/New-EPS-Requirements)