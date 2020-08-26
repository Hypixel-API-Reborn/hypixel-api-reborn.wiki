## Description
Returns player's status as [Status](https://github.com/StavZ/hypixel-api-reborn/blob/master/src/structures/Status.js) <br>

## Parameters
• Player's nickname or UUID

## Example

```js
hypixel.getStatus('StavZDev').then((status) => {
  // if an error occurred while fetching data
  if (status.error) return console.log(status.error);
  console.log(status)
}).catch(e => {
  // if an error occurred (e.g. Invalid API key, Connection Timed Out)
  console.log(e);
})
```

## Example response
```js
Status {
  online: true,
  game: Game { game: 'SKYWARS' },
  mode: 'solo_insane',
  map: 'Winterhelm'
}
```