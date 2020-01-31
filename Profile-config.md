
# Table of contents

* [Format](https://github.com/MoshiMoshi0/TTController/wiki/Profile-config#Format)
* Variables
  * [Name](https://github.com/MoshiMoshi0/TTController/wiki/Profile-config#Name)
  * [Guid](https://github.com/MoshiMoshi0/TTController/wiki/Profile-config#Guid)
  * [Ports](https://github.com/MoshiMoshi0/TTController/wiki/Profile-config#Ports)
  * [SpeedControllers](https://github.com/MoshiMoshi0/TTController/wiki/Profile-config#SpeedControllers)
  * [Effects](https://github.com/MoshiMoshi0/TTController/wiki/Profile-config#Effects)
* [Examples](https://github.com/MoshiMoshi0/TTController/wiki/Profile-config#Examples)

<br>

---

<br>

# Format

```
{
  "Name":  <string>,
  "Guid":  <guid>,
  "Ports": [<PortIdentifier>],

  "SpeedControllers": [<SpeedController>],
  "Effect": [<Effect>]
}
```

# Variables

## Name
Name of the profile

| Required | Default value | Example 
|----------|---------------|--------
| **Yes** | <pre>"Default"</pre> | <pre>"Name": "Top Fans"</pre>

## Guid
Unique GUID string in 8-4-4-4-12 format

Can be generated here: https://www.guidgen.com

| Required | Default value | Example 
|----------|---------------|--------
| **Yes** | Random Guid | <pre>"Guid": "10af9207-7e67-4581-9d13-506cad5d53c1"</pre>

## Ports
List of [PortIdentifier](https://github.com/MoshiMoshi0/TTController/wiki/PortIdentifier) objects

| Required | Default value | Example 
|----------|---------------|--------
| **Yes** | <pre>[]</pre> | <pre>"Ports": [<br>    [9802, 9101, 1],<br>    [9802, 9101, 3]<br>]</pre>

## SpeedControllers
List of [SpeedController](https://github.com/MoshiMoshi0/TTController/wiki/SpeedController) objects

| Required | Default value | Example 
|----------|---------------|--------
| **No** | <pre>[]</pre> | <pre>"SpeedControllers": [<br>    {...},<br>    {...}<br>]</pre>

## Effects
List of [Effect](https://github.com/MoshiMoshi0/TTController/wiki/Effect) objects

| Required | Default value | Example 
|----------|---------------|--------
| **No** | <pre>[]</pre> | <pre>"Effects": [<br>    {...},<br>    {...}<br>]</pre>

# Examples
```json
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
```