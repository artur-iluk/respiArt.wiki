![respiArt v4 CAD](https://www.facebook.com/photo.php?fbid=2544122419139425&set=a.2539500179601649&type=3&eid=ARA0CxKvAKoMbG1vE23yH9WqhfRwtFBfFLH2K3eqw5s6-VVUXYxrz0Dhr_ZI356pqFlnNpl2A8nlp_RK)
Welcome to the respiArt wiki!
respiArt - extremely simply and cheap ventilator with advanced automatic modes.

Current state and functions:
https://www.youtube.com/watch?v=BUc_lD-wEiQ

CMV – Continous Mandatory Ventilation
SIMV-PC – Synchronized Intermittent Mandatory Ventilation – Pressure Controlled
PRVC – Pressure Regulated Volume Controlled

Assumptions:
1. very simply mechanics with AMBU bag. AMBU provides valves and mixture with oxygen
2. arduino nano control
3. driven by stepper motor Nema 17 + DRV8255 driver
4. single point measurement of pressure 
5. function of warming and humidification of inspired air
6. 4-6 x 18650 battery power backup
7. setting on three potentiometers:
  a) frequency 10-20 breath/min. Set to minimum to activate automatic assist mode with pressure trigger
  b) volume of single breath [mL]
  c) inspiration pressure - maintained by control of stepper speed by actual pressure measurement
8. alarm LEDs:
  a) in assist mode - trigger not activated. Then mandatory breath is triggered
  b) set volume not achieved - due to set cycle time and set pressure limit; inspiration is stopped go to expiration phase.
  c) set pressure is not achieved during cycle for set volume - due to lack of resistance
9. Parameters and pressure history displayed on the small OLED display
