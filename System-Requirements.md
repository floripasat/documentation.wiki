### CDS
1.  FloripaSat total stored chemical energy will not exceed 100 Watt-Hours.  
*CDS 3.1.4*

2. In the actuated state, the FloripaSat kill switches shall electrically disconnect the
power system from the powered functions, this includes while it is integrated in the P-POD.  
*CDS 3.3.1,  3.3.3*
 
3. FloripaSat shall include a RBF pin.  
*CDS 3.3.7*

4. All diagnostics and battery charging within the P-POD shall be done while the deployment switch is depressed.  
*CDS 3.3.6.1*

5. FloripaSat kill switch toggles from the actuated state and back, the transmission and deployable timers shall reset to t = 0.  
*CDS 3.3.5*

6. FloripaSat will have one RF inhibit and RF power output of no greater than 1.5W.
*CDS 3.3.9.1*

7. FloripaSat outside static magnetic field must not be higher than 0.5 Gauss of the natural Earth Magnetic Field  
*CDS 3.1.10*

### Connections

8. EPS system shall provide a steady voltage for the other modules of the satellite, **except joinville payload**. The voltage variation must follow [ER 8]() requirement.  
*Team definition*

9. Main communication channel (OBDH and EPS) must have at least a **60 kbps data rate**  and a maximum error of 1 in 100 transmissions.  
*Team definition*

10. Data channel (OBDH uC and TT&C uC) must have at least a **45 kbps data rate**  and a maximum error of 1 in 100 transmissions.  
*Team definition*

11. **Redundancy channel** between TT&C and EPS must have at least a **4.8 kbps data rate** and a maximum error of 1 in 100 transmissions.  
*In case OBDH fails*

12. Antenna deployment busses must be dedicated.  
*To reduce the possibility of failure *

13. Antenna deployment busses must have at least a **90 kbps data rate** and a maximum error of 1 in 100 transmissions.  
*Team definition*

14. All microcontrollers of the core modules shall have a **debug bus** with at least a **4.8 kbps data rate ** and a maximum error of 1 in 100 transmissions.  
*Team definition*

