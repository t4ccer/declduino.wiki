Each yaml file used with declduino must follow this schema:
```yaml
board: [esp32] # required
name: string   # required
ssid: string   # required
pass: string   # required
mqtt: string   # required
port: number   # required
components:
- type: [digital-output | digital-input] # required
  name: string # required
  # Component specific fields are described in Components wiki page
```