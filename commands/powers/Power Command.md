## Usage

### Without Track param
```javascript
const options = {
    power: 0    
}

powerCommand(options)
// returns '<0>'
```

### With Track param
```javascript
const options = {
    power: 1,
    track: "MAIN"
}

powerCommand(options)
// returns '<1 MAIN>'
```