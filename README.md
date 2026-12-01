### EXPERIMENT-06-DEVELOPMENT-OF-LADDER-LOGIC-FOR-TIMER-ONDELAY-FUCTION-ON-PLC-HARDWARE-

### AIM 
To develop and execute a ladder logic program using an ON-Delay Timer (TON) in Delta SV2 PLC, and observe its behavior on PLC hardware.
### Hardware & Software Required:
Component	Specification
PLC	Delta SV2 Series (e.g., DVP-SV2)
Programming Cable	USB to RS232/RS485
PLC Software	WPLSoft (for programming Delta PLCs)
Input Devices	Push Button (NO)
Output Devices	LED Indicator / Lamp
Power Supply	24V DC for I/O, 230V AC for PLC (as per specs)
### Theory:
An ON-Delay Timer (TON) starts counting after the input condition is TRUE. The output turns ON after the preset time elapses.

## TON Instruction Format in Delta PLC:
T0 K500  // T0 = timer number, K500 = 500 x 10ms = 5 sec delay
Wiring Diagram (Example):
PLC Input	Description
X0	Push Button (NO)
Y0	Output Indicator (e.g., lamp)
## Ladder Logic Diagram:


|-----[ X0 ]------------[TON T0 K50]------------------|
|                                               |
|-----[ T0 ]------------------------------------[ Y0 ]|

X0: Start push button
T0: Timer 0
K50: Time delay (K50 = 50 × 10ms = 0.5 sec)
Y0: Output coil (Lamp or LED)
## Steps to Program in WPLSoft:
1.	Open WPLSoft and create a new project.
2.	Select PLC Model: DVP-SV2.
3.	In the ladder editor: Add a normally open contact X0.
4.	Add a TON instruction for T0 with preset K50.
5.	Add a normally open contact T0 connected to coil Y0.
6.	Compile the ladder logic.
7.	Connect PLC via USB and download the program.
8.	Set PLC to RUN mode.
Procedure:
•	Wire the push button to X0 and lamp to Y0.
•	Power ON the PLC and load the program.
•	Press X0; the timer starts.
•	After 0.5 sec, Y0 turns ON.
•	Release X0; the timer resets.
### Observation Table:
S.No	Input (X0)	Time Delay (sec)	Output (Y0)
1	Pressed	0.5	ON
2	Not Pressed	0	OFF


###  HARDWARE SETUP 

<img width="1600" height="900" alt="image" src="https://github.com/user-attachments/assets/da39b612-de31-4e9b-b9c8-708fdc2da42b" />



### LADDER LOGIC
<img width="1446" height="926" alt="Screenshot 2026-11-30 105421" src="https://github.com/user-attachments/assets/bdae74bd-720a-40fd-b267-bc37db380632" />

<img width="1442" height="918" alt="Screenshot 2026-11-30 105433" src="https://github.com/user-attachments/assets/bc9d792f-6e6b-4d3e-8fc8-ef640c72ef0d" />

<img width="1444" height="900" alt="Screenshot 2026-11-30 105643" src="https://github.com/user-attachments/assets/58c98460-20ea-40b9-9b54-393002e22b03" />

<img width="1696" height="942" alt="Screenshot 2026-11-30 105246" src="https://github.com/user-attachments/assets/12db8876-cd2a-4347-8b02-1af162ecaa3b" />


<img width="1696" height="952" alt="Screenshot 2026-11-30 105315" src="https://github.com/user-attachments/assets/b02ed6c8-5653-44a7-a601-59ad3cd42218" />


### Conclusion:
The ON-Delay timer function was successfully implemented using Delta SV2 PLC. The output activated after a 0.5-second delay once the input was turned ON.

