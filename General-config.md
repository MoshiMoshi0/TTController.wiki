> The config is by default located in `config.json` file. You can modify this in `TTController.Service.exe.Config` file by changing the value of `config-file` key. 

# Table of contents

* [Format](https://github.com/MoshiMoshi0/TTController/wiki/General-config#Format)
* Variables
  * [Profiles](https://github.com/MoshiMoshi0/TTController/wiki/General-config#Profiles)
  * [ComputerStateProfiles](https://github.com/MoshiMoshi0/TTController/wiki/General-config#ComputerStateProfiles)
  * [PortConfigs](https://github.com/MoshiMoshi0/TTController/wiki/General-config#PortConfigs)
  * [SensorConfigs](https://github.com/MoshiMoshi0/TTController/wiki/General-config#SensorConfigs)
  * [SensorTimerInterval](https://github.com/MoshiMoshi0/TTController/wiki/General-config#SensorTimerInterval)
  * [DeviceSpeedTimerInterval](https://github.com/MoshiMoshi0/TTController/wiki/General-config#DeviceSpeedTimerInterval)
  * [DeviceRgbTimerInterval](https://github.com/MoshiMoshi0/TTController/wiki/General-config#DeviceRgbTimerInterval)
  * [LoggingTimerInterval](https://github.com/MoshiMoshi0/TTController/wiki/General-config#LoggingTimerInterval)
* [Examples](https://github.com/MoshiMoshi0/TTController/wiki/General-config#Examples)

<br>

---

<br>

# Format

```
{
  "Profiles":  [<ProfileConfig>],
  "ComputerStateProfiles":  [<ComputerStateProfileConfig>],
  "PortConfigs":  [<PortConfig>],
  "SensorConfigs":   [<SensorConfig>],

  "SensorTimerInterval ": <int>,
  "DeviceSpeedTimerInterval": <int>,
  "DeviceRgbTimerInterval": <int>,
  "LoggingTimerInterval": <int>
}
```

# Variables

## Profiles
List of [ProfileConfig](https://github.com/MoshiMoshi0/TTController/wiki/Profile-config) objects

| Required | Default value | Example 
|----------|---------------|--------
| **Yes** | <pre>[]</pre> | <pre>"Profiles": [<br>    {...},<br>    {...}<br>]</pre>

## ComputerStateProfiles
List of [ComputerStateProfileConfig](https://github.com/MoshiMoshi0/TTController/wiki/Computer-state-profile-config) objects

| Required | Default value | Example 
|----------|---------------|--------
| No | <pre>[]</pre> | <pre>"ComputerStateProfiles": [<br>    {...},<br>    {...}<br>]</pre>

## PortConfigs 
List of [PortConfig](https://github.com/MoshiMoshi0/TTController/wiki/Port-config) objects

If [PortConfig](https://github.com/MoshiMoshi0/TTController/wiki/Port-config) is not configured for a port, a default [PortConfig](https://github.com/MoshiMoshi0/TTController/wiki/Port-config) will be used

| Required | Default value | Example 
|----------|---------------|--------
| No | <pre>[]</pre> | <pre>"PortConfigs": [<br>    {...},<br>    {...}<br>]</pre>

## SensorConfigs
List of [SensorConfig](https://github.com/MoshiMoshi0/TTController/wiki/Sensor-config) objects

If [SensorConfig](https://github.com/MoshiMoshi0/TTController/wiki/Sensor-config) is not configured for a sensor, a default [SensorConfig](https://github.com/MoshiMoshi0/TTController/wiki/Sensor-config) will be used

| Required | Default value | Example 
|----------|---------------|--------
| No | <pre>[]</pre> | <pre>"SensorConfigs": [<br>    {...},<br>    {...}<br>]</pre>

## SensorTimerInterval 
Determines timer delay for updating sensor values

Value in miliseconds

| Required | Default value | Example 
|----------|---------------|--------
| No | 250 | <pre>"SensorTimerInterval": 500</pre>

## DeviceSpeedTimerInterval
Determines timer delay for updating speed of devices

Value in miliseconds

| Required | Default value | Example 
|----------|---------------|--------
| No | 2500 | <pre>"DeviceSpeedTimerInterval": 3000</pre>

## DeviceRgbTimerInterval
Determines timer delay for updating led colors

Value in miliseconds

| Required | Default value | Example 
|----------|---------------|--------
| No | 32 | <pre>"DeviceRgbTimerInterval": 16</pre>

## LoggingTimerInterval
Determines timer delay for logging port and sensor data

Used only in **console mode**
Value in miliseconds

| Required | Default value | Example 
|----------|---------------|--------
| No | 5000 | <pre>"LoggingTimerInterval": 1000</pre>

# Examples
```json
{
  "Profiles": [
    {
      "Name": "Default",
      "Guid": "10af9207-7e67-4581-9d13-506cad5d53c1",
      "Ports": [
        [9802, 8101, 1]
      ],
      "SpeedControllers": [
        {
          "Type": "PwmSpeedController", 
          "Config": {
            "CurvePoints": [
              [30, 30],
              [45, 50],
              [55, 60],
              [65, 75],
              [75, 100]
            ],
            "Sensors": ["/intelcpu/0/temperature/8"],
            "Trigger": {
              "Type": "AlwaysTrigger"
            }
          }
        }
      ],
      "Effects": [
        {
          "Type": "SensorEffect",
          "Config": {
            "Sensors": ["/intelcpu/0/temperature/8"],
            "ColorGradient": [
              [40, [16, 16, 128]],
              [60, [16, 16, 16]],
              [86, [128, 16, 16]]
            ],
            "Trigger": {
              "Type": "AlwaysTrigger"
            }
          }
        }
      ]
    }
  ],
  "ComputerStateProfiles": [
    {
      "StateType": "Shutdown",
      "Ports": [
        [9802, 8101, 1]
      ],
      "Speed": 35,
      "EffectType": "Full",
      "EffectColors": [
        [255, 0, 0]
      ]
    }
  ],
  "PortConfigs": [
    {
      "Ports": [[9802, 8101, 1]],
      "Config": {
        "Name": "Top Fan",
        "LedRotation": [11],
        "LedReverse": [false]
      }
    }
  ],
  "SensorConfigs": [
    {
      "Sensors": ["/intelcpu/0/temperature/8"],
      "Config": {
        "CriticalValue": 90
      }
    }
  ]
}
```