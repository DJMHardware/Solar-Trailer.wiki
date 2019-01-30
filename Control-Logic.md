# Control Logic

***
## Charger
* Set lower than solar charge max voltage
* prioritize solar charger
* in manual charge mode to charge to full regardless of solar
* if battery is below 40% AC charge to kick in to 60% during daylight and after daylight to full if at night and drops below 40% to charge
* during daylight monitor amp hr meter if negative by ? the ac charge or solar  charge to bring amp hr back to even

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

