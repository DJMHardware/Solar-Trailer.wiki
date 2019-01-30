# Control Logic

***
## Charger
### Global Rules
* Set lower than solar charge max voltage
* prioritize solar charger
* in manual charge mode to charge to full regardless of solar
* if battery is below 40% AC charge to kick in to 60% during daylight and after daylight to full if at night and drops below 40% to charge
* during daylight monitor amp hr meter if negative by ? the ac charge or solar  charge to bring amp hr back to even
### Charger States
* Solar charging AC float
  * Charger relay on
  * Solar charger set to bulk voltage 
  * Ac charger need to be set to be funny hahah?
  * Monitor SOC for full
* Solar and AC floating
  * Charger relay off
  * Ac charger set to float voltage
  * Solar charger set to float voltage, solar charger set slightly higher than AC charger float voltage
* Solar N/A AC charging
  * Charger relay on
  * Ac charging set to bulk voltage
  * Monitor SOC for full
* Solar N/A AC N/A Generator charging
  * Charger relay on
  * Inverter charging set to bulk voltage
  * Monitor SOC for full
  




***

## Battery Protection
* Temperature shutdowns
  * turn off all charging and discharging
  * below 5 degrees charging is turned off
  * below -15 discharging is turned off
* Absolute charge shutdown
  * turn off solar charger
  * turn off AC charger
  * turn off Gen charger
* Absolute discharge shutdowns
  * turn off inverter
  * turn off 12v charge system
  * turn off interior loads 

***

## Generator
* manual charge only starts charging below 75%
* under 30% start generator to  full charge or auto shutdown limit
* Inverter charge system can be disabled manually if full generator draw is required for tool

