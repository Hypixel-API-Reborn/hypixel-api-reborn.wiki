## Description
Returns current player count as [Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number) <br>

## Parameters
*None*

## Example

```js
hypixel.getOnline().then((online) => {
  // if an error occurred while fetching data
  if (online.error) return console.log(online.error);
  console.log(stats)
}).catch(e => {
  // if an error occurred (e.g. Invalid API key, Connection Timed Out)
  console.log(e);
})
```

## Example response
```js
56204
```