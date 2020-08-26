## Description
Returns guild's data as [Guild](https://github.com/StavZ/hypixel-api-reborn/blob/master/src/structures/Guild/Guild.js) <br>
<br>
• [Guild Member](https://github.com/StavZ/hypixel-api-reborn/blob/master/src/structures/Guild/GuildMember.js) <br>
• [Guild Rank](https://github.com/StavZ/hypixel-api-reborn/blob/master/src/structures/Guild/GuildRank.js)

## Parameters
• 'name' | 'player' | 'id' <br>
• Guild name | Player's nickname or UUID | Guild ID

## Example

```js
hypixel.getPlayer('name', 'The Foundation').then((guild) => {
  // if an error occurred while fetching guild's data (e.g. Guild does not exist)
  if (guild.error) return console.log(guild.error);
  console.log(guild)
}).catch(e => {
  // if an error occurred (e.g. Invalid API key, Connection Timed Out)
  console.log(e);
})
```

## Example response
```js
Guild {
  id: '52e5719284ae51ed0c716c69',
  name: 'The Foundation',
  description: 'Hax <3 Ays Forum thread: https://hypixel.net/threads/the-foundation-f-1-legacy-guild-applications-open-questing-all-games.695949/',
  experience: 274003219,
  level: 98,
  createdAt: 1390768530176,
  joinable: true,
  publiclyListed: false,
  chatMuteUntil: 1588532297366,
  banner: {
    Base: '0',
    Patterns: [
      [Object], [Object],
      [Object], [Object],
      [Object], [Object],
      [Object], [Object],
      [Object], [Object]
    ]
  },
  tag: 'F',
  tagColor: Color { color: 'YELLOW' },
  legacyRank: 1,
  expHistory: [
    { day: '2020-08-25', exp: 189750 },
    { day: '2020-08-24', exp: 1227800 },
    { day: '2020-08-23', exp: 1313790 },
    { day: '2020-08-22', exp: 1499897 },
    { day: '2020-08-21', exp: 1302561 },
    { day: '2020-08-20', exp: 1052405 },
    { day: '2020-08-19', exp: 1181736 }
  ],
  achievements: { winners: 2627, experienceKings: 489954, onlinePlayers: 125 },
  preferredGames: [
    Game { game: 'ARCADE' },
    Game { game: 'LEGACY' },
    Game { game: 'SPEED_UHC' },
    Game { game: 'UHC' },
    Game { game: 'HOUSING' },
    Game { game: 'SUPER_SMASH' },
    Game { game: 'BUILD_BATTLE' },
    Game { game: 'PROTOTYPE' },
    Game { game: 'DUELS' },
    Game { game: 'SKYCLASH' },
    Game { game: 'WALLS3' },
    Game { game: 'TRUE_COMBAT' },
    Game { game: 'BEDWARS' },
    Game { game: 'MURDER_MYSTERY' },
    Game { game: 'SURVIVAL_GAMES' },
    Game { game: 'SKYWARS' },
    Game { game: 'TNTGAMES' },
    Game { game: 'BATTLEGROUND' },
    Game { game: 'MCGO' }
  ]
}
```