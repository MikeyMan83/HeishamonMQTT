# HeishamonMQTT
Simple plugin to manage Heishamon through MQTT


This [Domoticz](https://www.domoticz.com/) plugin is able to read and to control the Panasonic using the [Heishamon](https://github.com/IgorYbema/HeishaMon) module.

> **Fork notice:** this is a personal fork of [MarFanNL/HeishamonMQTT](https://github.com/MarFanNL/HeishamonMQTT) (dormant since January 2021), maintained by MikeyMan83 for a Panasonic Aquarea J-series heat pump on current HeishaMon firmware. Changes vs upstream are listed in the History below; the MIT license and upstream credits remain untouched.

# Prerequisites
To use Plugins in Domoticz please read : https://www.domoticz.com/wiki/Using_Python_plugins

# Installation

1. Create a folder [HeishamonMQTT] in the plugin folder of domoticz
2. Restart domoticz
3. Add in the Hardware the Heishamon MQTT plug in.
4. All devices are created, add them from the devices

# Update :

1. place the (new) mqtt.py and plugin.py in the HeishamonMQTT folder (overwrite the old-files)
2. In Hardware, select the HeishamonMQTT plugin and click on Update 
   !!! Do NOT click on delete, all the devices will also be removed then !!!
3. Add new devices when needed


# Devices added in 0.3.0
New devices are created automatically on the first MQTT message for their topic and appear as unused in the device list:
- Heat_Power_Production / Heat_Power_Consumption (watt: thermal heat production / electrical heat consumption)
- DHW_Power_Production / DHW_Power_Consumption (watt: thermal DHW production / electrical DHW consumption)
- Cool_Power_Production / Cool_Power_Consumption (watt, only created once the pump actually publishes cooling values)
- Quiet_Mode_Actual_State, Powerful_Mode_Actual_State (switch: the actual running state, not the configured level/time)
- Z1_Pump_State, Z2_Pump_State (switch)
- TwoWay_Valve_State (switch, on = heating side)
- Z1_Active (switch)

Note: on heat pumps with the "extra data block" (K/L series) the heat/DHW/cool power topics report invalid values; this fork targets the J-series, which does not publish the extra data block.

# Devices added in 0.4.0
Full support for current HeishaMon firmware (v4.x) MQTT topics:
- `extra/` topic prefix: the 6 extra-block power topics (`Heat/DHW/Cool_Power_*_Extra`) are created as Watt sensors. On heat pumps with the extra data block (K/L series and newer) these are the valid power values; the `main/` power topics report bogus values there.
- New state/config switches: Z2_Active, Heat_Cool_Switch_State, External_Switch_State, Bivalent_Boiler_Contact_State, Dry_Concrete_State, ThreeWay_Valve_State2, Buffer_Installed, DHW_Installed, Optional_PCB, Alt_External_Sensor, Anti_Freeze_Mode, External_Control, External_Heat_Cool_Control, External_Error_Signal, External_Compressor_Control, Backup_Heater_Enable, Cooling_Enable, SG_Ready_Control, Demand_Control, DHW_Defrost, Static_Pressure, Anti_Stick_Mode, Bivalent_External_Pump, Defrost_Signal
- New selector switches with level names: Solar_Mode, External_Pad_Heater, Liquid_Type, Bivalent_Mode, Bivalent_Advanced_Heat, Bivalent_Advanced_DHW, DHW_Sensor_Selection, Heating_Control, Smart_DHW, Quiet_Mode_Priority, DHW_Capacity_Mode, Bivalent_Operating_Mode, Extra_Pump_Use, Extra_Pump_Mode, DHW_Heater_Type, Heat_Pump_Type, Pump_Flowrate_Mode
- New numeric/counter devices: Max_Pump_Duty, Expansion_Valve, Z1_Valve_PID, Z2_Valve_PID, Water_Pressure
- Generic fallback: any other `main/` or `extra/` topic published by the firmware is created as a numeric or text device instead of being dropped, so the plugin keeps working with future topic additions
- Force_Heater_State is now also a command switch (publishes `commands/SetForceHeater`)
- Robustness: MQTT topics with too few path segments no longer raise IndexError


# Current status commands:
```
SetHeatpump			Set heatpump on or off	0=off, 1=on					tested	
SetHolidayMode			Set holiday mode on or off	0=off, 1=on				not tested
SetQuietMode			Set quiet mode level	0, 1, 2 or 3					tested	
SetPowerfulMode			Set powerful mode run time in minutes	0=off, 1=30, 2=60 or 3=90	tested	
SetZ1HeatRequestTemperature	Set Z1 heat shift or direct heat temperature	-5 to 5 or 20 to max	tested
SetZ1CoolRequestTemperature	Set Z1 cool shift or direct cool temperature	-5 to 5 or 20 to max	not tested
SetZ2HeatRequestTemperature	Set Z2 heat shift or direct heat temperature	-5 to 5 or 20 to max	not tested
SetZ2CoolRequestTemperature	Set Z2 cool shift or direct cool temperature	-5 to 5 or 20 to max	not tested
SetOperationMode		Sets operating mode	0=Heat only, 1=Cool only, 2=Auto, 3=DHW only
				, 4=Heat+DHW, 5=Cool+DHW, 6=Auto+DHW					not tested	
SetForceDHW			Forces DHW (Operating mode should be firstly set to one with DWH mode (3,4,5 or 6) to be effective. Please look at SET9 )	0, 1	not tested	
SetDHWTemp			Set DHW target temperature	40 - 75					not tested
SetForceDefrost			Forces defrost routine	0, 1						not tested	
SetForceSterilization		Forces DHW sterilization routine	0, 1				not tested	
SetZones                        Set zones to active  0 = zone 1 active, 1 = zone2 active, 2 = zone1 and zone2 active  tested                      
```

# ToDo:
- Check ForceDHW for correct operation mode
- Add influxDB support
- SetPump / SetPumpSpeed / SetCurves / SetFloorHeatDelta / SetFloorCoolDelta / SetDWHHeatDelta

# Common problems:
If you don't see the heishamon values in domoticz after enabling the plugin there are a few things you should check:
- Is heishamon receiving values from heatpump? (see heishamon webpage)
- Is heishamon correctly sending messages to mqtt broker? (see message in mqtt broker, for example with MQTT explorer)
- Is domoticz plugin correctly configured to point to the mqtt broker?
- Is 'allow new devices' enabled in domoticz?
- Do you have the most recent version of Heishamon firmware? (at least v1.0 is needed for plugin version 0.1.8 and up)


# History
```
Version 0.1.1 -> First version
Version 0.1.2 -> Added COP devices and Error (Text)

Version 0.1.3 ->
		- Round Set...RequestTemperature and SetDHWTemp 
		- check Set...RequestTemperature to be in range -5 to 5 and 20 to max (max is user variable maxTemp, default=50)
		- Check SetDHWTemp to be in range 40 to 75
		- Force_DHW_State only on/off (no unknown anymore)
Version 0.1.4 -> Fix: Switch only publish On (1) not Off (0) in MQTT
Version 0.1.5 -> Implemented S0 Support (2 devices)
Version 0.1.6 -> No change
Version 0.1.7 -> Use MQTT for S0 (panasonic_heat_pump/s0/Watt/x)
Version 0.1.8 -> Allow mqtt base topic to be set 
Version 0.1.9 -> Heishamon v1.0 + Zone (for older version of Heishamon take 0.1.8) 
Version 0.2.0 -> 
		- Change Error from Text to Alert
		- Add Heat Pump Model
		- Add Pump Duty		- 
Version 0.2.0 -> 
		- Added WattHourTotal to S0 (General,kWh)
		- Added Defrost Counter
		- Detect old Heishamon Firmware
		- Code cleanup
		



Version 0.3.0 -> (MikeyMan83 fork, 2026-12-04)
		- Add heat/DHW/cool power production & consumption sensors (watt, created on first message)
		- Add actual-state switches: Quiet_Mode_Actual_State, Powerful_Mode_Actual_State, Z1_Pump_State, Z2_Pump_State, TwoWay_Valve_State, Z1_Active
		- Fix ThreeWay_Valve_State selector LevelNames typo (DWH -> DHW) for newly created devices (existing devices keep their options)
		- Defrost Counter: no longer reset to 0 at plugin start, and increments only on real off->on transitions (fixes broken counting)
Version 0.4.0 -> (MikeyMan83 fork, 2026-12-04)
		- Support the extra/ topic prefix (XTOP power values for heat pumps with the extra data block)
		- Add state/config switches, selector switches and numeric devices for current firmware topics (see "Devices added in 0.4.0" above)
		- Generic fallback for unknown main/extra topics (numeric or text device) instead of dropping them
		- Force_Heater_State command switch (SetForceHeater)
		- Guard against short MQTT topic paths; clean up tab-only line in mqtt.py
Version 0.4.1 -> (MikeyMan83 fork, 2026-12-04)
		- Fix: Zone_Configuration (TOP146) is a raw configuration code, not a selector index; now falls through to the generic fallback instead of failing selector creation
Version 0.4.2 -> (MikeyMan83 fork, 2026-12-04)
		- Fix: selector switches without a predefined image (Solar_Mode, Bivalent_Mode, ...) now get Image=0 instead of an empty string, which could fail device creation in Domoticz
Version 0.4.3 -> (MikeyMan83 fork, 2026-12-04)
		- New: log line with the running version at every plugin start (version is read from the plugin header, so it can never go stale)
		- New: Plugin_Version text device showing the running plugin version
```
