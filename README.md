# EXPERIMENT NO. 5 – ZENER DIODE AS VOLTAGE REGULATOR

| **Name:** |THIRUMURUGAN K M S| **Reg. No.:** |212226040580|
|---|---|---|---|
| **Date:** |05/12/26| **Batch / Section:** |26ODJ102|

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

<img width="2920" height="1204" alt="exp 5 line reg" src="https://github.com/user-attachments/assets/2e497ca9-dace-4f60-9b9f-f1847a7c72fd" />



**Figure 1:** Zener voltage regulator – line regulation

### B. Load regulation

<img width="3168" height="1244" alt="exp 5 load reg" src="https://github.com/user-attachments/assets/429d46cb-cd90-487a-911e-d9f1bdbe2076" />



**Figure 2:** Zener voltage regulator – load regulation

## SIMULATION USING PROTEUS

Build the Zener regulator circuit in Proteus using the 1N4735A, the series resistor and the load. Vary the input voltage (line regulation) and the load resistance (load regulation), and paste screenshots showing the meter readings.

### A. Line regulation – simulation

<img width="702" height="325" alt="Line Regulation Output1" src="https://github.com/user-attachments/assets/2cc0dce7-650d-4ccf-9af2-ed104d60061c" />
<img width="711" height="348" alt="Line Regulation Output2" src="https://github.com/user-attachments/assets/9d7b1133-2f56-46f1-ad41-074d6cc2db43" />

**Figure 3:** Proteus simulation – line regulation

### B. Load regulation – simulation

<img width="963" height="471" alt="Load output1" src="https://github.com/user-attachments/assets/8130a4e2-3ecf-4925-bbcb-f51e60254f65" />
<img width="955" height="471" alt="Load output 2" src="https://github.com/user-attachments/assets/84a56784-9294-48e9-ae25-1fb1a25e5374" />

**Figure 4:** Proteus simulation – load regulation

## TABULATION

### A. Line regulation (RL = __5000 Ω______ Ω, constant)

| S. No. | Input voltage Vin (V) | Output voltage Vo (V) |
|:---:|:---:|:---:|
| 1 |8 |6.17 |
| 2 |10 |6.20 |
| 3 |12 |6.21 |
| 4 |14 |6.22 |
| 5 |16 |6.23 |
| 6 |18 |6.24 |
| 7 |20 |6.24 |
| 8 |22 |6.24 |

### B. Load regulation (Vin = ___15V_____ V, constant; VNL = ___6.24_____ V)

| S. No. | Load resistance RL (Ω) | Output voltage Vo (V) |
|:---:|:---:|:---:|
| 1 |10000 |6.22 |
| 2 |8000 |6.22 |
| 3 |5000 |6.22 |
| 4 |3000 |6.22 |
| 5 |2000 |6.22 |
| 6 |1000 |6.19 |
| 7 |850 |6.18 |
| 8 |700 |6.11 |

## FORMULAE

- **% Line regulation = (ΔVo / ΔVin) × 100**
- **% Load regulation = (VNL − VFL) / VFL × 100**
- **Series resistance Rs = (Vin − Vz) / (Iz + IL)**

ΔVo – change in output voltage; ΔVin – change in input voltage; VNL – no-load output voltage; VFL – full-load output voltage; Vz – Zener voltage; Iz – Zener current; IL – load current.

## MODEL GRAPH

### A. Line regulation (Vin vs Vo)

<img width="1125" height="1485" alt="Line Graph" src="https://github.com/user-attachments/assets/6ec72800-0d34-43d2-be77-e8284f8e1218" />


**Figure 5:** Line regulation characteristics

### B. Load regulation (RL vs Vo)

<img width="1125" height="1514" alt="Load Graph" src="https://github.com/user-attachments/assets/98bc53f5-580e-4996-89bd-2234eb420508" />


**Figure 6:** Load regulation characteristics

## RESULT

Thus, the Zener diode was used as a voltage regulator, and its line regulation and load regulation characteristics were obtained.
