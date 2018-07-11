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

<a id="2.2.1"/> 2.2.1 TThe Power Header must have a maximum charge current of 2950 mA.

<a id="2.2.2"/> 2.2.2 The Power Header must have a maximum charge current of 5900 mA.


#### <a id="2.3"/> 2.3 Mechanical Characteristics


<a id="2.3.1"/> 2.3.1 The batteries shall fixed in the batteries board by a 18650 battery holder.

<a id="2.3.2"/> 2.3.2 Tha battery holder should hold the batteries when have vibration on the sattelite.

<a id="2.3.3"/> 2.3.3 A mechanical holder shall placed over the batteries and screwed to the board.



