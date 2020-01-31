# Table of contents

* [Speed controller types](https://github.com/MoshiMoshi0/TTController/wiki/SpeedController#speed-controller-types)
* [Format](https://github.com/MoshiMoshi0/TTController/wiki/SpeedController#Format)
* Variables
  * [Type](https://github.com/MoshiMoshi0/TTController/wiki/SpeedController#Type)
  * [Config](https://github.com/MoshiMoshi0/TTController/wiki/SpeedController#Config)
* [Examples](https://github.com/MoshiMoshi0/TTController/wiki/SpeedController#Examples)

<br>

---

<br>

# Speed controller types

* [PwmSpeedController](https://github.com/MoshiMoshi0/TTController/wiki/PwmSpeedController)
* [StaticSpeedController](https://github.com/MoshiMoshi0/TTController/wiki/StaticSpeedController)
* [CopySpeedController](https://github.com/MoshiMoshi0/TTController/wiki/CopySpeedController)
* [DpsgSpeedController](https://github.com/MoshiMoshi0/TTController/wiki/DpsgSpeedController)

# Format

```
{
  "Type":  <string>,
  "Config":  <SpeedControllerConfig>,
}
```

# Variables

## Type
Name of the speed controller

See list of [available speed controllers](https://github.com/MoshiMoshi0/TTController/wiki/SpeedController#speed-controller-types)

| Required | Default value | Example 
|----------|---------------|--------
| **Yes** | | <pre>"Type": "PwmSpeedController"</pre>

## Config
Config of the speed controller

See wiki page of the speed controller you are configuring for documentation

| Required | Default value | Example 
|----------|---------------|--------
| Depends on speed controller | | <pre>"Config": {<br>    ...<br>}</pre>

# Examples
```json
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
```