## Requirements EPS

*Legend:*
*- M: Must Have*
*- S: Should Have*
*- C: Could Have*
*- W: Won't have*

### 1. Batteries Charge Board

#### <a id="1.1"/> 1.1 Interface

<a id="1.1.1"/> 1.1.1 Its necessary use a external board to charge de batteries before the flight. [M]

<a id="1.1.2"/> 1.1.2 This external board should be connected to the EPS board usind wires in the headers with ground and Vcc. [S]

<a id="1.1.3"/> 1.1.3 This board should have battery conditioning, temperature monitoring, charge termination, charge-status indication, and AutoComp charge-rate compensation in a single 8-pin IC. [M]


#### <a id="1.2"/> 1.2 Electrical Characteristics

<a id="1.2.1"/> 1.2.1 The voltage output typical of this board should be 8.4 V with a +/- 1% Voltage Accuracy as shows on [this table](https://github.com/floripasat/eps/wiki/External-Hardware#batteries-charger).[M]

<a id="1.2.2"/> 1.2.2 The current output typical of this board should be 1.52 A and don't be less then 1.385 neighter bigger then 1.677 A. [M]


#### <a id="1.3"/> 1.3 Mechanical Characteristics

<a id="1.3.1"/> 1.3.1 Its necessary use a external board to charge de batteries before the flight. [M]



### 2. Batteries Board

#### <a id="2.1"/> 2.1 Interface

<a id="2.1.1"/> 2.1.1 The batteries shall fixed on a auxiliary board called battery board.

<a id="2.1.2"/> 2.1.2 The batteries shall connected to the EPS PCB using a power header( 5X2IPS1-105-01-S-D) with 10 pins (5x2).


#### <a id="2.2"/> 2.2 Electrical Characteristics

<a id="2.2.1"/> 2.2.1 The batteries shall a Nominal Voltage of 3.78 V

<a id="2.2.2"/> 2.2.2 The batteries shall a minimum capacity of 2850 mAh

<a id="2.2.3"/> 2.2.3 TThe Power Header must have a maximum charge current of 2950 mA.

<a id="2.2.4"/> 2.2.4 The Power Header must have a maximum charge current of 5900 mA.

<a id="2.2.5"/> 2.2.5 The batterie board shall connected two batteries in series and should supply up to 22.2 Wh.

<a id="2.2.6"/> 2.2.6 The batteries shall a cut discharge cut-off voltage about 2.75 V.

<a id="2.2.7"/> 2.2.7 The operating temperature range of the batteries should be betwenn 0 and 45 º C.




#### <a id="2.3"/> 2.3 Mechanical Characteristics


<a id="2.3.1"/> 2.3.1 The batteries shall fixed in the batteries board by a 18650 battery holder.

<a id="2.3.2"/> 2.3.2 Tha battery holder should hold the batteries when have vibration on the sattelite.

<a id="2.3.3"/> 2.3.3 A mechanical holder shall placed over the batteries and screwed to the board.




### 3. Solar Panel

#### <a id="3.1"/> 3.1 Interface

<a id="3.3.1"/> 3.3.1 The satellite shall six solar panels.

<a id="3.3.2"/> 3.3.2 The solar panels shall connected two-by-two in parallel.

#### <a id="3.2"/> 3.2 Electrical Characteristics

<a id="3.2.1"/> 3.2.1 The solar panels shall be 30% efficiency, and between 29.8 % and 30.2 %.

<a id="3.2.2"/> 3.2.2 The optimal voltage should be between 4.64 V and 4.84 V.

<a id="3.2.3"/> 3.2.3 The current at optimal voltage should be between 490 mA and 508 mA.

<a id="3.2.4"/> 3.2.4 The maximum power should be between 2270 mW and 2400 mW.


#### <a id="3.3"/> 3.3 Mechanical Characteristics
