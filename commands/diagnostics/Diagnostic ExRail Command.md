## Usage

```javascript
const options = {
    enable: Enabled.ON // or 'ON'
}

diagnosticExRailCommand(options)
// returns '<D EXRAIL ON>'
```

```javascript
const options = {
    enable: Enabled.OFF // or 'OFF'
}

diagnosticExRailCommand(options)
// returns '<D EXRAIL OFF>'
```