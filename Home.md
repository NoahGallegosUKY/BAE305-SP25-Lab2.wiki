# Laboratory Report for Lab 2 of BAE305 Spring 2024
# Lab 2 – For Good Measure: Basic Circuits
* By: Noah Gallegos, Kyler Kromer
Submitted: 2/10/2025

# Summary
The objective of this lab was to gain hands-on experience with series and parallel circuits by building them on breadboards as well as a solder protoboard. We can then measure current and voltage correctly, as well as, develop soldering skills by assembling a series circuit. To measure current, we introduced interrupting the circuit, whereas on the other hand, we measured voltage by placing the DMM in parallel with the voltage source. The measurements allowed us to apply Kirchhoff's Current Law (KCL) and Kirchhoff's Voltage Law (KVL), and also Thevenin's Theorem, which simplifies complex circuits into an equivalent source and resistance. From our lab data, our Norton Current matched the calculated value almost identically, but both the equivalent resistance and thevenin voltage were off by a considerable amount. This leads us to believe user error caused this either during the measurement stage, or the calculation stage. 

# Materials
List materials used in the lab (not the testing equipment, but that used to build the lab project)
8 Resistors (R1 = 1 kOhm, R2 = 2.2 kOhm, R3 = 5.1 kOhm, Part 2: R1 = 4.7 kOhm, R2 = 6.8 kOhm, R3 = 15 kOhm, R4 = 220 kOhm, R5 = RL = 2.2kOhm), Solder Protoboard, Soldering Station, small piece of solder, wires 

# Assembly Procedures
Provide basic summary of steps performed in lab (**Do not copy and paste from lab assignment.**) The important part here is to provide detail that you had to develop in the lab which will be more important in later labs.
You must include Schematics, Engineering Drawings, and Programming if appropriate in this section.

Step 1: The first step of this lab included using the Fluke DMM to record the resistor values to see how accurate the DMM was. 

Step 2: The second step was to build the first circuit that will be shown below, using the soldering kit. The steps to solder a breadboard in depth will be located in the test procedures. The soldering station needs to be set to 700 degrees Celsius to heat up. 

<img width="206" alt="image" src="https://github.com/user-attachments/assets/b9f2a4c4-0a2a-4399-9a07-2c9809e1864d" /> 

Figure 1: An image showing the schematic for the first circuit to be soldered. 

Step 3: Tin the soldering iron by first placing the soldering iron on the dry brass wool, then use the solder and touch the tip of the soldering iron to the solder to apply a small bead of solder to the tip. 

Step 4: Build the circuit in the protoboard and flip the protoboard upside down to prepare to solder. Then, using the solder and soldering iron, place the solder  in connection with the component you want to solder and move the tip to the solder, this will create a cone-shaped bead that will adhere to the component and protoboard, successfully soldering the component to the board. At the end, make sure to solder one end of the two wires to the terminals of R1 and R3 in order to connect the power supply. 

<img width="606" alt="image" src="https://github.com/user-attachments/assets/1d15cbda-3753-49db-82ed-a16ed4079559" />

Figure 2: The successful soldered breadboard with the cone-shaped beads of solder.

<img width="611" alt="image" src="https://github.com/user-attachments/assets/939eaff2-fe27-4b02-8974-18bf1727a5b9" />

Figure 3: The front side of the circuit that is successfully soldered. 

Step 5: The fourth step involves measuring the values of the soldered breadboard components. First, set the DC Power Supply to 10VDC and connect it to the circuit. You will do this by connecting the ground and power leads to the wires that are unconnected. 

<img width="606" alt="image" src="https://github.com/user-attachments/assets/65d07681-6903-41f0-8aa0-917f5d872ed9" />

Figure 4: This image shows how to connect the DMM and DC power supply to the soldered breadboard to read the values. **Note, the DMM in the photo is turned off, but to measure the voltage drop you would move the DMM dial to the V with the straight line above it and click the yellow button to switch to DC reading. 

Step 6: Take the voltage drop readings across each resistor by connecting the DMM in parallel with the circuit component you are measuring. Reference Figure 4 if you would like to see how this can be done. 

Step 7: The next step of the lab is to measure the current that is flowing through the circuit. This can be done by interrupting the circuit and placing the DMM in series with the circuit. You must connect the DMM leads to the COM (black lead) and mA, microA setting for the red lead. Make sure to turn off the DMM before doing this so you do not burn up the DMM.  

Part 2-Parallel Circuit

Step 8: The first step of the parallel circuit section is to measure the resistor values using the DMM in order to make sure the resistors are close to the expected value. Refer to step 1 in the test procedure section to know how to do this. 

Step 9: Next, using the breadboard, build the circuit that is in the image below. Make sure to connect the resistors correctly and also the power supply and ground. 

<img width="427" alt="image" src="https://github.com/user-attachments/assets/c24f2c05-23c1-4062-8ab1-881a349d6a9e" />

Figure 5: Circuit that needs to be built on the breadboard

Step 10: Use the DMM to verify that the DC Power Supply System is within 0.1V of the stated voltage on the Power Supply. You can do this by connect the leads of the Power supply to the DMM (red to red and black to black) and setting the dial to DC voltage (V with the straight line then press the yellow button). Make sure the leads on the DMM are connected to the black COM port and the VOhms port. 

Step 11: Step 9 involves measuring the current through each of the resistors in the circuit. This can be done by interrupting the circuit at the component you want to measure and connecting the DMM to the circuit. A picture below shows the DMM and the interruption of the circuit. 

<img width="610" alt="image" src="https://github.com/user-attachments/assets/94e606d4-0ce7-4ae4-9ac2-9dd641ac7396" />

Figure 6: Shows how to interrupt the circuit to read the current at the different resistors. 

Part 2.2-KVL

Step 12: Step 10 involves measuring the voltages across all of the resistors in the parallel circuit in figure 5. In order to do this, you must connect the DMM in parallel with the circuit to read the voltage drop for each resistor. This can be done by connecting one end of the DMM to one leg of the resistor and the other end of the DMM to the other leg of the resistor. Make sure the DMM is connected to the COM and VOhm port and the dial is selected to the V with the straight line and the is set to read DC (clicking yellow button). 

Step 13: Calculate the expected voltage drop for each resistor using Ohm's law and the currents recorded in the table. The formula for Ohm's Law is V = I*R where V is the voltage drop in volts, I is the current in amps, and R is the resistance in Ohms. 

Part 2.3 - Thevenin and Norton 
Step 14: This step relates to Thevenin's theorem which allows us to simplify the circuit but still have it be equivalent. For this step, you will remove R5 (refer to figure 5). A picture of the new circuit is below. 

<img width="337" alt="image" src="https://github.com/user-attachments/assets/4ff7a09b-a751-4545-ae88-03afefe41fe5" />

Figure 7: Image of the Thevenin circuit. 

Step 15: Measure the voltage across R4, by placing the DMM in parallel with the resistor. Therefore, connect one end of the DMM to the leg of the resistor and the other end of the DMM to the other leg of the resistor. This value is the same as the VTH. 

Step 16: Using the DMM in current mode, connect it to the terminals of R4 to short circuit the load terminals, and measure the Norton Current (IN). 

Step 17: Remove the Power Supply Leads from the circuit and replace them with one wire joining the disconnected end of R1 with the disconnected ends of R3 or R4. Then, measure the equivalent resistance for the whole circuit using the DMM. 

# Test Equipment
1. Fluke 87 V DMM
2. Power Supply

# Test Procedures

Step 1: Make sure to measure the resistor values by setting the leads into the black "COM" and red "Ohms" ports and then setting the dial to measure Ohms. Then touch each lead to the leg of the resistor to gather the values. 

Step 2: How to Solder: First, clean the surfaces to be joined, then apply some of the solder to the tip of the soldering iron. Next, place the piece of solder up against the joint that is going to be formed, then slowly lower the soldering iron onto the joint and piece of solder, allowing a bead to form before removing the soldering iron. Lastly, a cone-shaped bead should form for a successful solder. 

Steps 3-6: Can be done from steps explained in assembly procedure

Step 7: The next step of the lab is to measure the current that is flowing through the circuit. This can be done by interrupting the circuit and placing the DMM in series with the circuit. You must connect the DMM leads to the COM (black lead) and mA, microA setting for the red lead. Make sure to turn off the DMM before doing this so you do not burn up the DMM.  

Steps 8-9: Can be done from steps explained in assembly procedure

Step 10: Use the DMM to verify that the DC Power Supply System is within 0.1V of the stated voltage on the Power Supply. You can do this by connect the leads of the Power supply to the DMM (red to red and black to black) and setting the dial to DC voltage (V with the straight line then press the yellow button). Make sure the leads on the DMM are connected to the black COM port and the VOhms port. 

Step 11: Step 9 involves measuring the current through each of the resistors in the circuit. This can be done by interrupting the circuit at the component you want to measure and connecting the DMM to the circuit. 

Step 12: Step 10 involves measuring the voltages across all of the resistors in the parallel circuit in figure 5. In order to do this, you must connect the DMM in parallel with the circuit to read the voltage drop for each resistor. This can be done by connecting one end of the DMM to one leg of the resistor and the other end of the DMM to the other leg of the resistor. Make sure the DMM is connected to the COM and VOhm port and the dial is selected to the V with the straight line and the is set to read DC (clicking yellow button). 

Step 13-14: Can be done from steps explained in assembly procedure

Step 15: Measure the voltage across R4, by placing the DMM in parallel with the resistor. Therefore, connect one end of the DMM to the leg of the resistor and the other end of the DMM to the other leg of the resistor. This value is the same as the VTH. 

Step 16: Using the DMM in current mode, connect it to the terminals of R4 to short circuit the load terminals, and measure the Norton Current (IN). You can do this by interrupting the circuit and connecting the DMM in series and taking the reading with the dial on the mA setting and the red lead plugged into the mA/microA port and black lead plugged into COM port. 

Step 17: Remove the Power Supply Leads from the circuit and replace them with one wire joining the disconnected end of R1 with the disconnected ends of R3 or R4. Then, measure the equivalent resistance for the whole circuit using the DMM. This can be done by measuring across the whole circuit. 

# Test Results
Results for Part 1-Series Circuit, Step 5 from Assembly Procedures 

| Resistor | Voltage Drop | Current |
| -------- | ------------ | ------- |
| 1000     | 1.203 V      | ------- |
| 2200     | 2.665 V      | ------- |
| 5100     | 6.135 V      | ------- |
| -------- | ------------ | 1.23 mA |

Results from Part 2-Parallel Circuit 
| Current  | Measured Value | 
| -------- | ------------   | 
| I1       | 1.82 mA        | 
| I2/3     | 0.18 mA        | 
| I4       | 0.03 mA        | 
| I5/L     | 1.40 mA.       |
| -------- | ------------   | 

The currents are labeled on this figure accordingly: 

<img width="408" alt="image" src="https://github.com/user-attachments/assets/f5fed524-915d-4892-bbd1-c68ee664c991" />


Figure 8: Parallel circuit with the currents labeled. 

Results from Part 2-Parallel Circuit
| Voltage  | Measured Value | Calculated Voltages |
| -------- | ------------   | ------------------- |
| V1       | 8.45 V         | 8.534 V             |
| V2       | 3.536 V        | 3.74 V              |
| V3       | 3.538 V        | 3.68 V              |
| V4       | 3.537 V        | 3.08 V              |
| -------- | ------------   | ------------------- |

Results for the Power 
| Circuit Element | Calculated Power |
| --------------- | ---------------- |
| Source          | 2.203 mW         |
| R1              | 1.37 mW          |
| R2/3            | 0.517 mW         |
| R4              | 0.0633 mW        |
| R5              | 4.932 mW         |


Results from Part 2-Parallel Circuit
| -------- | Measured Value | Calculated |
| -------- | ------------   | -----------|
| VTH      | 9.69 V         | 11.76V     |
| IN       | 2.58 mA        | 2.53 mA    |
| RTH/RN   | 3.784 kOhms    | 4.607 kOhms|
| -------- | ------------   | ---------- |


# Discussion
1. **Q1** Are the measured currents in agreement with Kirchhoff’s Current Law? Kirchhoff's Current Law states that the total current entering a node in a circuit must equal the total current leaving the node. using KCL and comparing it to the measured current they are in agreement.
2. **Q2** Compare the measured values and the calculated values. Are these in
agreement with Kirchhoff’s Voltage Law? After calculating out voltage using Ohm's Law and Kirchhoff's Voltage Law, the values summed together were equal, however, each voltage didn't measure to be the same as the measured voltages. There are multiple reasons that may have caused this such as measurement errors when putting the DMM in parallel with the resistors, or wires having their own small resistance, and possibly errors in our calculations.
3. **Q3** Calculate the power delivered by the power supply and the power
dissipated by every resistor. Is the power delivered by the power supply equal to the total power
dissipated? No. However, R2/3, R4 and R5 were equal in voltage as expected due to these resistors being in parallel with one another. The total voltage measured summed to be around 9.628 V which is below 12 volts. The calculated voltage came to be around 9.9 V which is also below the intended voltage throughout the circuit.
4. **Q4** Using circuit analysis, calculate RTH, IN, and VTH, and compare them with
the measured values. Are the calculated values in agreement with the measured values? after calculating out the Thevenin Voltage and comparing it to the measured voltage, current, and resistance the conclusion is that only our current were the same as our measured values. this could be due to calculation errors, inaccurate DMM readings, not accounting for internal resistance and many other factors that would lead to these differences.

# Conclusion
Summarize what your aim was, what you did and what were the most important results. If you have any ideas or feedback about the lab you can propose them here (no complaints).

The main aim of this lab was to use two different circuits (series and parallel) to verify KVL, KCL, Thevenin, Norton, and the Superposition Theorem. In addition, the aim of this lab also included successfully soldering a circuit on a protoboard. To verify these laws, we used a series and parallel circuit and measured the voltage drop and currents of each resistor, along with calculating the voltage drop and current using mathematical formulas. In addition, we removed the load resistor to create an equivalent resistance circuit with Thevenin voltage and Norton Current. The current flowing through the series circuit was found to be 1.23 mA and the main results were regarding the Thevenin voltage, Norton Current, and Equivalent Resistance. For the Thevenin voltage, we measured a value of 9.69V and calculated a value of 11.76V. For the Norton current our measured value was 2.58 mA and the calculated value was 2.53 mA. Lastly, the equivalent resistance of the circuit was measured as 3.784 kOhms and the calculated value was 4.607 kOhms. Therefore, user error was the most likely contribution to the Thevenin voltage and equivalent resistance values being so different between the measured and calculated values. 

As for feedback on the lab, this lab was a very good lab that taught us how to solder a breadboard and solder components, and also taught us how to create equivalent circuits using the Thevenin theorem. 
