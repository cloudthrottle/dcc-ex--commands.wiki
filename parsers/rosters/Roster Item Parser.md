## Usage

### Without button details

```javascript
const message = `<j 70 "My Loco">` // would come from the Command Station

const commandParams = parseCommand(message)
const rosterItem = rosterItemParser(commandParams)

console.log(rosterItem);

// {
//   key: 'j',
//   params: {
//     cabId: 70,
//     display: 'My Loco',
//     functionButtons: []
//   },
//   status: 'success'
// }

```

### With button details

```javascript
const message = `<j 70 "My Loco" "Flash/Ring/*Blast">` // would come from the Command Station

const commandParams = parseCommand(message)
const rosterItem = rosterItemParser(commandParams)

console.log(rosterItem);

// {
//   key: 'j',
//   params: {
//     cabId: 70,
//     display: 'My Loco',
//     functionButtons: [
//       {
//         display: 'Flash',
//         kind: 'toggle'
//       },
//       {
//         display: 'Ring',
//         kind: 'toggle'
//       },
//       {
//         display: 'Blast',
//         kind: 'press'
//       }
//     ]
//   },
//   status: 'success'
// }

```
