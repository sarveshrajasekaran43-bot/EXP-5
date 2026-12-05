# EXPERIMENT NO. 5 – ZENER DIODE AS VOLTAGE REGULATOR

| **Name:sarvesh . R** | | **Reg. No.:26013036** | |
|---|---|---|---|
| **Date:29/11/26** | | **Batch / Section:26ODJo84** | |

---

## AIM

To study the Zener diode as a voltage regulator and to obtain its line regulation and load regulation characteristics.

## APPARATUS REQUIRED

| S. No. | Name of the apparatus | Range | Quantity |
|:---:|:---:|:---:|:---:|
| 1 | Zener diode | 1N4735A | 1 |
| 2 | Resistors | 1 kΩ, 10 kΩ | 1 each |
| 3 | Regulated power supply | (0–30) V DC | 1 |
| 4 | Breadboard | — | 1 |
| 5 | Digital ammeter | (0–200) mA | 1 |
| 6 | Digital voltmeter | (0–20) V DC | 1 |
| 7 | Decade resistance box (load RL) | — | 1 |
| 8 | Connecting wires | — | As required |
| 9 | Simulation software | Proteus Design Suite | 1 |

## THEORY

A Zener diode is a heavily doped p-n junction diode, specially made to operate in the breakdown region. When reverse biased beyond a particular voltage, called the Zener breakdown voltage (Vz), it starts conducting heavily. Once it conducts, it maintains an almost constant voltage across its terminals whatever the current through it, i.e. it has a very low dynamic resistance. A series resistor Rs is connected to limit the current, since a high current can permanently damage the device.

In a Zener voltage regulator, the Zener diode is connected in reverse bias in parallel with the load, and the series resistor Rs is connected between the supply and the load. Any change in input voltage or load current changes the Zener current, while the output voltage across the load stays nearly constant at Vz.

**Line regulation:** the ability of the regulator to keep the output voltage constant when the input voltage varies, with the load kept constant.

**Load regulation:** the ability of the regulator to keep the output voltage constant when the load resistance (load current) varies, with the input voltage kept constant.

## PRECAUTIONS

1. While doing the experiment, do not exceed the ratings of the Zener diode; this may damage the diode.
2. Connect the voltmeter and ammeter in correct polarities as shown in the circuit diagram.
3. Do not switch ON the power supply unless the circuit connections have been checked as per the circuit diagram.

## PROCEDURE

### A. Line regulation

1. Connections are made as per the line regulation circuit diagram, with a fixed load resistance RL.
2. Vary the regulated power supply (input) voltage Vin in steps.
3. For each input voltage, note the output voltage Vo across the load and tabulate the readings.
4. Plot a graph of input voltage Vin (x-axis) versus output voltage Vo (y-axis).

### B. Load regulation

1. Connections are made as per the load regulation circuit diagram.
2. Set the input voltage Vin to a constant value above the Zener voltage.
3. Note the no-load output voltage VNL with the load disconnected.
4. Connect the load and vary the load resistance RL in steps; note the output voltage Vo for each value and tabulate the readings.
5. Plot a graph of load resistance RL (x-axis) versus output voltage Vo (y-axis).

## CIRCUIT DIAGRAM

### A. Line regulation
<img width="714" height="1600" alt="WhatsApp Image 2026-12-05 at 23 26 32" src="https://github.com/user-attachments/assets/04f686ac-44f8-4f61-9f2d-a58b62449c28" />


**Figure 1:** Zener voltage regulator – line regulation

### B. Load regulation

<img width="743" height="1600" alt="WhatsApp Image 2026-12-05 at 23 26 13" src="https://github.com/user-attachments/assets/14cc65d1-ef46-47fc-9ab4-f340a32a62db" />


**Figure 2:** Zener voltage regulator – load regulation

## SIMULATION USING PROTEUS

Build the Zener regulator circuit in Proteus using the 1N4735A, the series resistor and the load. Vary the input voltage (line regulation) and the load resistance (load regulation), and paste screenshots showing the meter readings.

### A. Line regulation – simulation
<img width="1048" height="606" alt="Screenshot 2026-12-05 233234" src="https://github.com/user-attachments/assets/c189e347-daf6-44e6-881b-2a3358a1a305" />


**Figure 3:** Proteus simulation – line regulation

### B. Load regulation – simulation

<img width="997" height="557" alt="Screenshot 2026-12-05 233243" src="https://github.com/user-attachments/assets/aeee373d-96b1-4efa-bf15-d4a73d7fa63a" />


**Figure 4:** Proteus simulation – load regulation

## TABULATION

### A. Line regulation (RL = ________ Ω, constant)
<img width="1005" height="647" alt="Screenshot 2026-12-05 233251" src="https://github.com/user-attachments/assets/6b8a9411-f34f-41c0-a455-5f1f6a6bb5fb" />

### B. Load regulation (Vin = ________ V, constant; VNL = ________ V)
<img width="1022" height="692" alt="Screenshot 2026-12-05 233259" src="https://github.com/user-attachments/assets/18eec303-af88-4270-82ba-e9c88db8d567" />


## FORMULAE

- **% Line regulation = (ΔVo / ΔVin) × 100**
- **% Load regulation = (VNL − VFL) / VFL × 100**
- **Series resistance Rs = (Vin − Vz) / (Iz + IL)**

ΔVo – change in output voltage; ΔVin – change in input voltage; VNL – no-load output voltage; VFL – full-load output voltage; Vz – Zener voltage; Iz – Zener current; IL – load current.

## MODEL GRAPH

### A. Line regulation (Vin vs Vo)

<img width="772" height="398" alt="Screenshot 2026-12-05 233814" src="https://github.com/user-attachments/assets/575fbb4b-8f87-4aab-96a9-011698931701" />


**Figure 5:** Line regulation characteristics

### B. Load regulation (RL vs Vo)

<img width="627" height="505" alt="Screenshot 2026-12-05 233824" src="https://github.com/user-attachments/assets/ab054931-1aad-47f0-944a-054e4ad9a51c" />


**Figure 6:** Load regulation characteristics

## RESULT

Thus, the Zener diode was used as a voltage regulator, and its line regulation and load regulation characteristics were obtained.
