## Accessories
### [Accessory Command](./commands/accessories/accessory.md)


## Cabs
### Cab Functions Command
#### Usage
```javascript
const options = {
  cab: 22,
  func: 14,
  value: 0
}

cabCommand(options)
// returns '<F 22 14 0>'
```

### Forget All Cabs Command
#### Usage
```javascript
forgetAllCabsCommand()
// returns '<->'
```

### Forget Cab Command
#### Usage
```javascript
const options = {
  cab: 22
}

forgetCabCommand(options)
// returns '<- 22>'
```
