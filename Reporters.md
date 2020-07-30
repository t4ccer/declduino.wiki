Reporters are used to send data from device to mqtt server.  
Available reporters:
## on-change
OnChange reporter will send data when read signal changed. After detecting change reporter will wait for `debounce` milliseconds with detecting another change.
### Schema
```yaml
type: on-change # required
debounce: milliseconds # required
```
### Available for
- `digital-input`

## on-time
OnTime reporter will send data every `interval` seconds
### Schema
```yaml
type: on-time # required
interval: seconds # required
```
### Available for
- `digital-input`

