# Initial setup
- Add MQTT integration. Guide [here](https://www.home-assistant.io/integrations/mqtt/).

# Components
`declduino` now provides **beta** support for home assistant `configuration.yaml` file generation. Run `declduino hass -h` for more info.
## Digital Input
```yaml
binary_sensor:
  - platform: mqtt
    name: <Your-custom-name>
    unique_id: <device-name>_<component-name>
    state_topic: "declduino/<device-name>/<component-name>"
    payload_on: "1"
    payload_off: "0"
```
## Digital output
```yaml
light:
  - platform: mqtt
    name: <Your-custom-name>
    unique_id: <device-name>_<component-name>
    command_topic: "declduino/<device-name>/<component-name>"
    payload_on: "1"
    payload_off: "0"
```
## PWM output
```yaml
light:
  - platform: mqtt
    name: <Your-custom-name>
    unique_id: <device-name>_<component-name>
    payload_on: "1"
    payload_off: "0"
    command_topic: "declduino/<device-name>/<component-name>/mode"
    brightness_command_topic: "declduino/<device-name>/<component-name>/pwm"
```