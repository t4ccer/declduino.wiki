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


## PWM Output
Digital output component can be used to control dimmable LEDs, lights, etc.
```yaml
type: pwm-output # required
name: string # required
pin: number # required
```
### Control topic
- declduino/`device-name`/`component-name`/pwm  
  Topic that controls pwm output. Message body should contain decimal number in range 0-255.
- declduino/`device-name`/`component-name`/mode  
  Topic that if pin should output pwm or not. Message body should contain `'1'` or `'0'`.

## DS18b20
Not finished yet. Documentation will be available after finishing it