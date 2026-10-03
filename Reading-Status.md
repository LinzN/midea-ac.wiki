# Reading status

```java
AcState s = ac.refresh();

if (s.isPower()) {
    System.out.printf("%s, set %.1f, room %.1f, fan %s%n",
            s.getMode(), s.getTargetTemperature(), s.getIndoorTemperature(), s.getFanSpeed());
}
```

- `refresh()` asks the unit and returns a snapshot.
- `getState()` returns the last known snapshot without network traffic.
- A snapshot never changes once you have it.

The first `refresh()` on a new client takes longer. See [How it behaves](How-It-Behaves).

## Missing values

Getters that return `Double`, `Integer` or `Boolean` give `null` until the unit has reported that value. Many units never send energy or service data, so always handle `null`:

```java
Double watts = s.getRealtimePower();
if (watts != null) {
    System.out.println(watts + " W");
}
```

Temperatures are always Celsius, even if the unit's display is set to Fahrenheit.

## Basic state

| Getter | Type | Content |
|---|---|---|
| `isPower()` | boolean | switched on |
| `getMode()` | OperatingMode | selected mode; kept while the unit is off |
| `getActiveMode()` | OperatingMode | like `getMode()`, but `null` while off |
| `getTargetTemperature()` | double | set point, 0.5 steps |
| `getIndoorTemperature()` | Double | room temperature |
| `getOutdoorTemperature()` | Double | outdoor temperature |
| `getIndoorHumidity()` | Integer | percent |
| `getFanSpeed()` | FanSpeed | fan preset |
| `getFanSpeedRaw()` | int | 1 to 100, 102 = auto |
| `getSwingMode()` | SwingMode | off, vertical, horizontal, both |
| `getPreset()` | Preset | comfort, eco, boost, sleep, away or none |
| `isScreenDisplay()` | boolean | LED display on |
| `isFullDust()` | boolean | filter needs cleaning |
| `getMinTemperature()`, `getMaxTemperature()` | Double | allowed set point range for the current mode |
| `getErrorCode()` | int | 0 if none |
| `isAvailable()` | boolean | false after a refresh failed |
| `getLastUpdate()` | Instant | time of the last successful refresh |

Flags: `isEco()`, `isBoost()`, `isSleep()`, `isComfort()`, `isFrostProtect()`, `isPowerSaving()`, `isAuxHeating()`, `isDry()`, `isSmartEye()`, `isNaturalWind()`, `isAnion()`, `isFahrenheit()`, `isBreezeless()`, `isIndirectWind()`, `isOutSilent()`, `isSound()`, `isSelfClean()`, `isScreenDisplayAlternate()`, `hasFreshAir()`, `isFreshAirPower()`, `getFreshAirFanSpeed()`, `getHorizontalVane()`, `getVerticalVane()`, `getRateSelect()`, `getPmv()`.

## Energy and runtime

| Getter | Unit |
|---|---|
| `getRealtimePower()` | W |
| `getTotalEnergyConsumption()` | kWh, lifetime |
| `getTotalOperatingConsumption()` | kWh |
| `getCurrentEnergyConsumption()` | kWh, current run |
| `getElectrifyTime()` | hours since the unit got mains power |
| `getTotalOperatingTime()` | hours, lifetime |
| `getCurrentOperatingTime()` | hours, current run |

If these look wrong, try a different `powerAnalysisMethod`, see [Connecting](Connecting#energy-encoding).

## Service data

Engineering values that the Midea app doesn't show. Only some units report them.

| Getter | Content |
|---|---|
| `getCompressorFrequency()`, `getTargetCompressorFrequency()` | Hz |
| `getCompressorCurrent()`, `getCompressorVoltage()` | raw values, unit not documented |
| `getCompressorPower()` | W |
| `getIndoorAmbientTemperature()` | T1, indoor return air |
| `getIndoorCoilTemperature()` | T2, indoor coil |
| `getOutdoorCoilTemperature()` | T3, outdoor coil |
| `getOutdoorAmbientTemperature()` | T4, outdoor air sensor |
| `getDischargePipeTemperature()` | TP, compressor discharge |
| `getIndoorFanSpeed()`, `getTargetIndoorFanSpeed()` | RPM |
| `getOutdoorFanSpeed()` | RPM |
| `getWaterPumpRunning()` | condensate pump |

Next: [Controlling the unit](Controlling-the-Unit)
