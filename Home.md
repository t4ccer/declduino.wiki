declduino is a declarative way to create arudino-based IOT devices. declduino transpiles declarative yaml file that describes your IOT device into c++ arduino code.

Declduino uses mqtt to communication so to use declduino for your IOT devices you must have mqtt server
## Usage
- Create .yaml file with your board description (examples are in /examples/ folder). Yaml file schema is described [here](wiki/Yaml-file-schema)
- Run `declduino your-file.yaml`
- Compile outputted .ino file. You can use Arduino IDE or Arduino CLI for that
- Upload binary to your board  

In future there will be docker image that can handle all these steps

## Enviroment configuration
### arduino-cli configuration
- Install arduino-cli following official [guide](https://arduino.github.io/arduino-cli/installation/)
- Run `arduino-cli config init`
- Add custom board url to board manager (File should be in `~.arduino15/arduino-cli.yaml`):
    - For ESP32 add `https://dl.espressif.com/dl/package_esp32_index.json`
- `arduino-cli core update-index`
- `arduino-cli core install esp32:esp32`
- `arduino-cli lib install PubSubClient`
- When component requires additional library install it with `arduino-cli lib install <lib-name>`
### espota.py
- Install `python3`
- Download [espota.py script](https://github.com/esp8266/Arduino/blob/master/tools/espota.py)
