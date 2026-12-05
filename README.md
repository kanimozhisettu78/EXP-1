## EXPERIMENT NO. 1 – VERIFICATION OF KIRCHHOFF'S LAWS

| **Name: KANIMOZHI S |  | **Reg. No.:26016001 |  |
|---|---|---|---|
| **Date:10/10/2026 | | **Batch / Section:2026-2027| |

---

## AIM

a. To verify Kirchhoff's Voltage Law (KVL) for the given circuit.

b. To verify Kirchhoff's Current Law (KCL) for the given circuit.

## APPARATUS REQUIRED

| S. No. | Component | Range / Rating | Quantity |
|:---:|:---:|:---:|:---:|
| 1 | Resistor | 1 kΩ | 3 |
| 2 | DC Voltmeter | 0–30 V | 3 |
| 3 | DC Ammeter | 0–0.2 A | 3 |
| 4 | Breadboard | — | 1 |
| 5 | Regulated Power Supply (RPS) | 0–30 V | 1 |
| 6 | Connecting wires | As required | As required |
| 7 | Simulation software | Proteus Design Suite | 1 |

## THEORY

**Kirchhoff's Voltage Law (KVL):** The algebraic sum of all voltage rises and voltage drops around any closed loop in an electrical circuit is zero.

**Kirchhoff's Current Law (KCL):** The algebraic sum of currents at any node is zero. In other words, the total current entering a node is equal to the total current leaving the node.

## PROCEDURE

### A. Verification of KVL

1. Connect the circuit as shown in the KVL circuit diagram.
2. Ensure that the RPS output is set to zero volts before switching it on.
3. Check that all meters are correctly connected and set to their zero positions.
4. Switch on the RPS and gradually set the required input voltage within the specified range.
5. Measure and record the voltage across each resistor using the voltmeters.
6. Repeat the measurements for different input-voltage values and tabulate the readings.

### B. Verification of KCL

7. Connect the circuit as shown in the KCL circuit diagram.
8. Ensure that the RPS output is set to zero volts before switching it on.
9. Check that all meters are correctly connected and set to their zero positions.
10. Switch on the RPS and gradually set the required input voltage within the specified range.
11. Measure and record the current in each branch using the ammeters.
12. Repeat the measurements for different input-voltage values and tabulate the readings.

## CIRCUIT DIAGRAMS

### A. KVL circuit diagram

<img width="188" height="382" alt="Screenshot 2026-12-06 000233" src="https://github.com/user-attachments/assets/430df33f-8716-48a3-b857-124b244fdf10" />


**Figure 1:** KVL verification circuit

### B. KCL circuit diagram

<img width="167" height="320" alt="Screenshot 2026-12-06 000144" src="https://github.com/user-attachments/assets/4b523aa8-4680-481d-a480-9b9ca6f37f8c" />

**Figure 2:** KCL verification circuit

## SIMULATION USING PROTEUS

Build the KVL and KCL circuits in Proteus using the same resistor values and supply voltage as the hardware circuit. Place DC voltmeters and DC ammeters from the Virtual Instruments mode, run the simulation, and paste a screenshot showing the meter readings for each circuit.

### A. KVL simulation

<img width="808" height="451" alt="Screenshot 2026-12-05 235915" src="https://github.com/user-attachments/assets/992b030e-ea5b-4fe2-a006-b0ac03e513e2" />


**Figure 3:** Proteus simulation of KVL circuit

### B. KCL simulation

<img width="685" height="357" alt="Screenshot 2026-12-05 235950" src="https://github.com/user-attachments/assets/24c03320-02d7-467b-97dc-c6b672cdb742" />


**Figure 4:** Proteus simulation of KCL circuit

## OBSERVATION AND TABULATION

### A. KVL – Voltage measurements
<img width="1544" height="677" alt="Screenshot 2026-12-06 003959" src="https://github.com/user-attachments/assets/94244ca0-46c8-4b4c-998b-6a0496f29ffd" />


### B. KCL – Current measurements
<img width="213" height="595" alt="Screenshot 2026-12-06 004134" src="https://github.com/user-attachments/assets/f39925a2-60c3-4cce-960d-fc54ea49ed3d" />


## CALCULATIONS

### A. KVL

According to KVL, **Vs = VR1 + VR2 + VR3**.

Substitute the observed values and verify that the algebraic sum of the voltage drops is approximately equal to the supply voltage.

<img width="610" height="1280" alt="image" src="https://github.com/user-attachments/assets/c3f0437f-1b62-477d-be7e-b3fd62037adf" />

<img width="1080" height="1112" alt="image" src="https://github.com/user-attachments/assets/ca82f686-6987-4be8-87ba-93dd3df306c6" />


**Figure 5:** KVL calculation

### B. KCL

According to KCL, **It = I1 + I2 + I3**.

Substitute the observed values and verify that the total current entering the node is approximately equal to the sum of the branch currents.

<img width="634" height="1280" alt="image" src="https://github.com/user-attachments/assets/ae55b1d0-d479-48a0-86d7-c93396946593" />
<img width="961" height="1280" alt="image" src="https://github.com/user-attachments/assets/c06e1912-492c-487f-8e79-3985c5baa00f" />


**Figure 6:** KCL calculation

## RESULT

Thus, Kirchhoff's Voltage Law (KVL) and Kirchhoff's Current Law (KCL) were verified experimentally and through Proteus simulation for the given circuits.
