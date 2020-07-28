Reporters are used to send data from device to mqtt server.  
Available reporters:
## on-change
OnChange reporter will send data when read signal changed.
### Schema
```yaml
type: on-change # required
```
### Available for
- `digital-input`

## on-time
OnTime reporter will send data every `interval` number of **seconds**
### Schema
```yaml
type: on-time # required
interval: number # required
```
### Available for
- `digital-input`

