## Description
Returns current player count as [Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number) <br>

## Parameters
*None*

## Example

```js
hypixel.getOnline().then((online) => {
  console.log(online)
}).catch(e => {
  // if an error occurred (e.g. Invalid API key, Connection Timed Out)
  console.log(e);
})
```

## Example response
```js
56204
```