## Description
Returns list of active boosters as Array of [Booster](https://github.com/StavZ/hypixel-api-reborn/blob/master/src/structures/Boosters/Booster.js) <br>

## Parameters
*None*

## Example

```js
hypixel.getBoosters().then((boosters) => {
  // if an error occurred while fetching data
  if (boosters.error) return console.log(boosters.error);
  console.log(boosters)
}).catch(e => {
  // if an error occurred (e.g. Invalid API key, Connection Timed Out)
  console.log(e);
})
```

## Example response
```js
[
  Booster {
    purchaser: '978ddb705a8e43618e41749178c020b0',
    amount: 2,
    originalLength: 3600,
    remaining: 3595,
    activated: 1545244519133,
    game: Game { game: 24 }
  },
  Booster {
    purchaser: 'dfe1bb0a4220421486506ba487cdb530',
    amount: 3,
    originalLength: 3600,
    remaining: 3600,
    activated: 1586351429371,
    game: Game { game: 23 }
  },
  Booster {
    purchaser: '33967032a0a34897bd1703abeb4f1e9c',
    amount: 2,
    originalLength: 3600,
    remaining: 2402,
    activated: 1598004433371,
    game: Game { game: 51 }
  },
  Booster {
    purchaser: 'dccb732c11ad45f5b020ea0bc7c53782',
    amount: 2,
    originalLength: 3600,
    remaining: 3600,
    activated: 1598009585891,
    game: Game { game: 51 }
  },
  Booster {
    purchaser: 'ddbc57253e8e4d2d86c792ddebc80e3d',
    amount: 2,
    originalLength: 3600,
    remaining: 3600,
    activated: 1598013147872,
    game: Game { game: 51 }
  },
  Booster {
    purchaser: 'a42c9ee1b3f14b62ba29789bfc87261f',
    amount: 2,
    originalLength: 3600,
    remaining: 3600,
    activated: 1598021572609,
    game: Game { game: 51 }
  },
  Booster {
    purchaser: 'f1f75b719cfb4d458403115ed18ed37d',
    amount: 2,
    originalLength: 3600,
    remaining: 3600,
    activated: 1598026045570,
    game: Game { game: 51 }
  },
  Booster {
    purchaser: '565af51ad68646a78a698de9cb947256',
    amount: 2,
    originalLength: 3600,
    remaining: 3600,
    activated: 1598029174238,
    game: Game { game: 51 }
  },
  Booster {
    purchaser: '0600950b7b594cb2b7d8e695666329ab',
    amount: 2,
    originalLength: 3600,
    remaining: 3600,
    activated: 1598029357514,
    game: Game { game: 51 }
  },
  Booster {
    purchaser: 'cfdb6b47bcec4eb1b44f984280a4937a',
    amount: 2,
    originalLength: 3600,
    remaining: 3600,
    activated: 1598029672826,
    game: Game { game: 51 }
  },
  Booster {
    purchaser: 'db24837e558b4134aac713b11091d87d',
    amount: 2,
    originalLength: 3600,
    remaining: 3600,
    activated: 1598038767443,
    game: Game { game: 51 }
  },
  ...
]
```