declduino is a declarative way to create arudino-based IOT devices. declduino transpiles declarative yaml file that describes your IOT device into c++ arduino code.

Declduino uses mqtt to communication so to use declduino for your IOT devices you must have mqtt server
## Usage
- Create .yaml file with your board description (examples are in /examples/ folder). Yaml file schema is described [here](wiki/Yaml-file-schema)
- Run `declduino your-file.yaml`
- Compile outputted .ino file. You can use Arduino IDE or Arduino CLI for that
- Upload binary to your board  

In future there will be docker image that can handle all these steps