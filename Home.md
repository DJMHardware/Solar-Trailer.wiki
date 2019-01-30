# Welcome to the Solar-Trailer wiki

***

## Battery
### Logic
* over temp / under temp
* limit charge cycling could use amp hour meter
### Exposed values
* SOC
* Voltage
* Charge Current Limit

***

## Solar Charger
### Logic
* Bulk Charge 
* Float
* Highest priority
### Exposed values
* output power
* net battery current
* net amp hours
* generated amp hours

***

## 120v charger
### Logic
* lower priority than solar charger
* mostly float so battery doesn't discharge while plugged in
* charger consists of 2 power supplies and 4 regulator circuits
* some times depending on current requirements one power supply optionally will be shut down
### Exposed values
* actual output voltage
* actual output current
* set voltage limit
* set current limit
* dc Output enable disable
* maybe amp hrs consumed

***

## Generator
### Logic
* monitor for over heating
* auto start / Shutdown timer
### Exposed values
* voltage output
* voltage current
* start / stop
* manual start
* run timer

***

## 12 volt system / charger
### Logic
### Exposed values
* Current draw
* Voltage draw 
* 12v load status
* Load switching
