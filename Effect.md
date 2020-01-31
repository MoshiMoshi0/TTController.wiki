# Table of contents

* [Effect types](https://github.com/MoshiMoshi0/TTController/wiki/Effect#effect-types)
* [Format](https://github.com/MoshiMoshi0/TTController/wiki/Effect#Format)
* Variables
  * [Type](https://github.com/MoshiMoshi0/TTController/wiki/Effect#Type)
  * [Config](https://github.com/MoshiMoshi0/TTController/wiki/Effect#Config)
* [Examples](https://github.com/MoshiMoshi0/TTController/wiki/Effect#Examples)

<br>

---

<br>

# Effect types

* [BlinkEffect](https://github.com/MoshiMoshi0/TTController/wiki/BlinkEffect)
* [PerLedColorEffect](https://github.com/MoshiMoshi0/TTController/wiki/PerLedColorEffect)
* [FlowEffect](https://github.com/MoshiMoshi0/TTController/wiki/FlowEffect)
* [FullColorEffect](https://github.com/MoshiMoshi0/TTController/wiki/FullColorEffect)
* [PulseEffect](https://github.com/MoshiMoshi0/TTController/wiki/PulseEffect)
* [SpectrumEffect](https://github.com/MoshiMoshi0/TTController/wiki/SpectrumEffect)
* [RippleEffect](https://github.com/MoshiMoshi0/TTController/wiki/RippleEffect)
* [WaveEffect](https://github.com/MoshiMoshi0/TTController/wiki/WaveEffect)
* [SensorEffect](https://github.com/MoshiMoshi0/TTController/wiki/SensorEffect)
* [SoundEffect](https://github.com/MoshiMoshi0/TTController/wiki/SoundEffect)
* [RawEffect](https://github.com/MoshiMoshi0/TTController/wiki/RawEffect)
* [RazerConnectEffect](https://github.com/MoshiMoshi0/TTController/wiki/RazerConnectEffect)
* [PingPongEffect](https://github.com/MoshiMoshi0/TTController/wiki/PingPongEffect)

# Format

```
{
  "Type":  <string>,
  "Config":  <EffectConfig>,
}
```

# Variables

## Type
Name of the effect

See list of [available effects](https://github.com/MoshiMoshi0/TTController/wiki/Effect#effect-types)

| Required | Default value | Example 
|----------|---------------|--------
| **Yes** | | <pre>"Type": "SensorEffect"</pre>

## Config
Config of the effect

See wiki page of the effect you are configuring for documentation

| Required | Default value | Example 
|----------|---------------|--------
| Depends on effect | | <pre>"Config": {<br>    ...<br>}</pre>

# Examples
```json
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
```