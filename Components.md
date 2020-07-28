## Digital output
Digital output component can be used to control LEDs, lights, relays, etc.
### Schema
```yaml
type: digital-output # required 
name: string # required
pin: number # required
```

## Digital input
Digital input component can be used to read signals from buttons, switches, etc.
### Schema
```yaml
type: digital-output # required 
name: string # required
pin: number # required
reporters: # optional
- # reporters are described in Reporters wiki page
```
### Available reporters:
- `on-change`
- `on-time`

