## Accessories
### Accessory Command
#### Usage
```javascript
const linearAddressOptions = {
  address: 1234,
  active: 0
}

accessoryCommand(linearAddressOptions)
// returns '<a 1234 0>'

// :------ OR ------:

const dualCoilAddressOptions = {
  address: {
    primaryAddress: 1234,
    subAddress: 2
  },
  active: 1
}

accessoryCommand(dualCoilAddressOptions)
// returns '<a 1234 2 1>'
```
#### Type Definitions
```typescript
type ParseAddressParams = number | DualCoilAddress

interface AccessoryCommandParams {
    address: ParseAddressParams;
    active: Active;
}

accessoryCommand: (params: AccessoryCommandParams) => string;
```

## Cabs
### Cab Functions Command
#### Usage
```javascript
const options = {
  cab: 22,
  func: 14,
  value: 0
}

cabCommand(params)
// returns '<F 22 14 0>'
```