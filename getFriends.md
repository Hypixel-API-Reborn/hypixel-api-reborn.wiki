## Description
Returns player's friend list as Array of [Friend](https://github.com/StavZ/hypixel-api-reborn/blob/master/src/structures/Friend.js)

## Parameters
• Player's nickname or UUID

## Example
```js
hypixel.getFriends('StavZDev').then((friends) => {
  // if an error occurred while fetching data (e.g. Player does not exist)
  if (friends.error) return console.log(friends.error);
}).catch(e => {
  // if an error occurred (e.g. Invalid API key, Connection Timed Out)
  console.log(e);
})
```

## Example response
```js
[
  Friend {
    sender: '52d9a36f66ce4cdf9a56ad9724ae9fb4',
    receiver: '08ed0052b8b841a5be20c4ba643f7ff7',
    friendSince: 1511519844217
  },
  Friend {
    sender: '52d9a36f66ce4cdf9a56ad9724ae9fb4',
    receiver: '1f5b04ce01d743b8a385019be12612ff',
    friendSince: 1528363745834
  },
  Friend {
    sender: '52d9a36f66ce4cdf9a56ad9724ae9fb4',
    receiver: 'a36032c818844fadb5ffce49d363323f',
    friendSince: 1545905804709
  },
  Friend {
    sender: '5c04726420ed4d328cb81feea9162dca',
    receiver: '52d9a36f66ce4cdf9a56ad9724ae9fb4',
    friendSince: 1513356605946
  },
  Friend {
    sender: 'b051defe261b45e6b745602a32fd6903',
    receiver: '52d9a36f66ce4cdf9a56ad9724ae9fb4',
    friendSince: 1521611271670
  },
  Friend {
    sender: 'a9ff8c7aa4924d93b74b5ad41eb6ff59',
    receiver: '52d9a36f66ce4cdf9a56ad9724ae9fb4',
    friendSince: 1525518320525
  },
  Friend {
    sender: 'd400a10defd440cfbf386c00075cfab5',
    receiver: '52d9a36f66ce4cdf9a56ad9724ae9fb4',
    friendSince: 1527513425847
  },
  Friend {
    sender: '5c0f1c6f18fe41e2adc4f5b78d16ae04',
    receiver: '52d9a36f66ce4cdf9a56ad9724ae9fb4',
    friendSince: 1534412298372
  },
  Friend {
    sender: 'c8dde884f5c2469d9f89342aef0e2eac',
    receiver: '52d9a36f66ce4cdf9a56ad9724ae9fb4',
    friendSince: 1536814328191
  },
  Friend {
    sender: '7de73b0908334aa883469713d8f591d5',
    receiver: '52d9a36f66ce4cdf9a56ad9724ae9fb4',
    friendSince: 1561092074634
  },
  Friend {
    sender: '9b498f3e849d4d3ebe721132a380009c',
    receiver: '52d9a36f66ce4cdf9a56ad9724ae9fb4',
    friendSince: 1565010479585
  },
  Friend {
    sender: '66eea2dcf13b4206b5015bb44d5e8195',
    receiver: '52d9a36f66ce4cdf9a56ad9724ae9fb4',
    friendSince: 1576162288073
  },
  Friend {
    sender: '2d657faa050f47d7aeba807d871cac30',
    receiver: '52d9a36f66ce4cdf9a56ad9724ae9fb4',
    friendSince: 1596399275285
  }
]
```