## Description
Returns watchdog statistics as [WatchdogStats](https://github.com/StavZ/hypixel-api-reborn/blob/master/src/structures/Watchdog/Stats.js) <br>

## Parameters
*None*

## Example

```js
hypixel.getWatchdogStats().then((stats) => {
  // if an error occurred while fetching data
  if (stats.error) return console.log(stats.error);
  console.log(stats)
}).catch(e => {
  // if an error occurred (e.g. Invalid API key, Connection Timed Out)
  console.log(e);
})
```

## Example response
```js
WatchdogStats {
  byWatchdogTotal: 5406576,  
  byWatchDogLastMinute: 3,   
  byWatchdogRollingDay: 3952,
  byStaffTotal: 1765876,     
  byStaffRollingDay: 2154    
}
```