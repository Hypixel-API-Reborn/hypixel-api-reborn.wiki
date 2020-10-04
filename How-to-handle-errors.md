Works with hypixel-api-reborn v2.3.0 and newer.

```js
const Errors = HypixelAPIReborn.Errors; // List of errors that can be returned.

hypixel.getPlayer('randomName123').then((player) => {
 // your code
}).catch(e => {
  if (e.message === Errors.PLAYER_DOES_NOT_EXIST) {
    console.log(`Player randomName123 does not exist`);
  } else {
    console.log('Another error')
  }
})
```