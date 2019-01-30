# Control Logic

***
## Charger
### Global Rules
* Solar charger to turn on when battery SOC drops below 75%
* When AC is plugged in if battery below 75% SOC charge to full once until AC power is cycled
* During daytime if SOC drops below 60% turn AC charging on to full
* During nighttime if SOC drops below 40% turn AC charging on to 80%
* During daylight monitor amp hr meter if negative by ? the ac charge or solar  charge to bring amp hr back to even
* under 30% start generator to  full charge or auto shutdown limit
### Charger States
* Solar charging AC float
  * Charger relay on
  * Solar charger set to bulk voltage 
  * Ac charger need to be set to follow solar voltage -1volt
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

## Ac Charger
* in manual charge mode to charge to full regardless of solar

***

## Generator
* manual charge only starts charging below 75%
* Inverter charge system can be disabled manually if full generator draw is required for tool

