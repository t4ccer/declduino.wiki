## Digital output
Digital output component can be used to control LEDs, lights, relays, etc.
### Schema
```yaml
type: digital-output # required 
name: string # required
pin: number # required
```
### Control topic
- declduino/`device-name`/`component-name`/  
After receiving `'1'` will set output pin to `HIGH`.  
After receiving `'0'` will set output pin to `LOW`.  
After receiving `'s'` will switch output pin state.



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
### Available reporters
- `on-change`
- `on-time`
### Output topic
- declduino/`device-name`/`component-name`/   
Body will contain `'0'` or `'1'` respectively for `LOW` and `HIGH` value on pin.
