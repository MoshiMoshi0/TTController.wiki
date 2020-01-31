#### Configuration

| Variable | Required | Description | Default value | Example 
|----------|----------|-------------|---------------|---------
| Profiles | **Yes** | List of [Profile](https://github.com/MoshiMoshi0/TTController/wiki/Profile-config) objects | <pre>[]</pre> | <pre>"Profiles": [<br>    {...},<br>    {...}<br>]</pre>
| ComputerStateProfiles | No | List of [ComputerStateProfile](https://github.com/MoshiMoshi0/TTController/wiki/Computer-state-profile-config) objects | <pre>[]</pre> | <pre>"ComputerStateProfiles": [<br>    {...},<br>    {...}<br>]</pre>
| PortConfigs | No | List of [PortConfig](https://github.com/MoshiMoshi0/TTController/wiki/Port-config) objects<br>If [PortConfig](https://github.com/MoshiMoshi0/TTController/wiki/Port-config) is not present for a given port, a default [PortConfig](https://github.com/MoshiMoshi0/TTController/wiki/Port-config) will be used | <pre>[]</pre> | <pre>"PortConfigs": [<br>    {...},<br>    {...}<br>]</pre>
| SensorTimerInterval | No | Determines timer delay for updating sensor values<br><br>Value in miliseconds | 250 | <pre>"SensorTimerInterval": 500</pre>
| DeviceSpeedTimerInterval| No | Determines timer delay for updating speed of devices<br><br>Value in miliseconds | 2500 | <pre>"DeviceSpeedTimerInterval": 3000</pre>
| DeviceRgbTimerInterval| No | Determines timer delay for updating led colors<br><br>Value in miliseconds | 32 | <pre>"DeviceRgbTimerInterval": 16</pre>
| LoggingTimerInterval| No | Determines timer delay for logging port and sensor data<br><br>Used only in **console mode**<br><br>Value in miliseconds | 5000 | <pre>"LoggingTimerInterval": 1000</pre>

#### Example

```
{
  "Profiles":  [
    {
      ...
    }
  ],
  "ComputerStateProfiles":  [
    {
      ...
    }
  ],

  "PortConfigs":  [
    {
      ...
    }
  ],
  "SensorConfigs":   [
    {
      ...
    }
  ],

  "SensorTimerInterval ": "250",
  "DeviceSpeedTimerInterval": "2500",
  "DeviceRgbTimerInterval": "32",
  "LoggingTimerInterval": "5000"
}
```