## EXPERIMENT NO. 1 – VERIFICATION OF KIRCHHOFF'S LAWS

| **Name: KANIMOZHI S |  | **Reg. No.:26016001 |  |
|---|---|---|---|
| **Date:10/10/2025| | **Batch / Section:2026-2027 | |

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

<img width="188" height="382" alt="Screenshot 2026-12-06 000233" src="https://github.com/user-attachments/assets/5d414032-9750-4681-b736-5228764dee05" />

**Figure 1:** KVL verification circuit

### B. KCL circuit diagram

<img width="167" height="320" alt="Screenshot 2026-12-06 000144" src="https://github.com/user-attachments/assets/7858fd30-2573-405a-b46f-5a43571a826b" />

**Figure 2:** KCL verification circuit

## SIMULATION USING PROTEUS

Build the KVL and KCL circuits in Proteus using the same resistor values and supply voltage as the hardware circuit. Place DC voltmeters and DC ammeters from the Virtual Instruments mode, run the simulation, and paste a screenshot showing the meter readings for each circuit.

### A. KVL simulation

<img width="808" height="451" alt="Screenshot 2026-12-05 235915" src="https://github.com/user-attachments/assets/6983d77d-dffb-43cc-9a50-a18a89abe726" />


**Figure 3:** Proteus simulation of KVL circuit

### B. KCL simulation

<img width="685" height="357" alt="Screenshot 2026-12-05 235950" src="https://github.com/user-attachments/assets/edd88278-1249-442d-bc24-8461a8787da1" />


**Figure 4:** Proteus simulation of KCL circuit

## OBSERVATION AND TABULATION

### A. KVL – Voltage measurements
<img width="224" height="475" alt="Screenshot 2026-12-06 000318" src="https://github.com/user-attachments/assets/2f09a16d-effe-4679-aa9d-3836554a84be" />


### B. KCL – Current measurements

<img width="213" height="595" alt="Screenshot 2026-12-06 004134" src="https://github.com/user-attachments/assets/9c9e2a0d-0460-4d3f-a2ac-61430320c0c1" />


### A. KVL

According to KVL, **Vs = VR1 + VR2 + VR3**.

Substitute the observed values and verify that the algebraic sum of the voltage drops is approximately equal to the supply voltage.

<img width="826" height="644" alt="image" src="https://github.com/user-attachments/assets/f18c4a74-0c42-4f46-8196-1be744f54c94" />
<img width="886" height="640" alt="{94DE5459-5960-49AE-B153-12826A8E2EC7}" src="https://github.com/user-attachments/assets/0e29ef2c-ceb1-4c4c-94ce-ee3607db112b" />

**Figure 5:** KVL calculation

### B. KCL

According to KCL, **It = I1 + I2 + I3**.

Substitute the observed values and verify that the total current entering the node is approximately equal to the sum of the branch currents.

<img width="927" height="715" alt="{30E7DA4E-33D6-42A8-9F47-ED0FBE2D0EB5}" src="https://github.com/user-attachments/assets/6a2c7f57-2ead-4f6b-b308-8056f3d4308c" />
<img width="714" height="688" alt="{D4A6F44B-A8DC-4425-A02D-0E61AE0CFFBE}" src="https://github.com/user-attachments/assets/76c06ec7-d830-4976-8a7c-3b8f79d36b9d" />

**Figure 6:** KCL calculation

## RESULT

Thus, Kirchhoff's Voltage Law (KVL) and Kirchhoff's Current Law (KCL) were verified experimentally and through Proteus simulation for the given circuits.
