## Description
Returns information about specified API key as [KeyInfo](https://github.com/StavZ/hypixel-api-reborn/blob/master/src/structures/KeyInfo.js) <br>

## Parameters
*None*

## Example

```js
hypixel.getKeyInfo().then((info) => {
  console.log(info)
}).catch(e => {
  // if an error occurred (e.g. Invalid API key, Connection Timed Out)
  console.log(e);
})
```

## Example response
```js
KeyInfo {
  key: 'API-KEY',
  owner: '52d9a36f-66ce-4cdf-9a56-ad9724ae9fb4',
  limitPerMinute: 120,
  requestsInPastMin: 1,
  totalRequests: 19147
}
```