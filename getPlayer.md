## Description
Returns player's data as [Player](https://github.com/StavZ/hypixel-api-reborn/blob/master/src/structures/Player.js)

## Parameters
• Player's nickname or UUID
• Player search options (optional. *scroll to second example*)

## Examples
```js
hypixel.getPlayer('StavZDev').then((player) => {
  console.log(player)
}).catch(e => {
  // if an error occurred (e.g. Player does not exist, Invalid API key, Connection Timed Out)
  console.log(e);
})
```
If you want player's guild in [Player](https://github.com/StavZ/hypixel-api-reborn/blob/master/src/structures/Player.js), you have to add an option. <br>
It requires 2 API requests! (First - Player, Second - Guild)
```js
hypixel.getPlayer('StavZDev', { guild: true }).then((player) => {
  // if player isn't in guild
  console.log(player.guild) // null
})
```

## Example response
```js
Player {
  nickname: 'StavZDev',
  uuid: '52d9a36f66ce4cdf9a56ad9724ae9fb4',
  history: [
    'StavZ',
    'GravitonSurge',
    'StavZDev'
  ],
  rank: 'MVP+',
  mcVersion: '1.8.9',
  lastLogin: 1597582461436,
  firstLogin: 1505345803214,
  recentlyPlayedGame: Game { game: 'SKYWARS' },
  plusColor: Color { color: 'DARK_GREEN' },
  karma: 4729201,
  achievementPoints: 4170,
  totalExperience: 25567778,
  level: 140.56,
  guild: null,
  socialmedia: [
    { name: 'Twitter', link: 'https://twitter.com/StavZDev' },
    { name: 'YouTube', link: 'https://www.youtube.com/channel/UCQcOYjpXiDEWpb34eBtObtQ' },
    { name: 'Hypixel', link: 'https://hypixel.net/members/imstavz.1246904/' },
    { name: 'Discord', link: 'StavZ#2020' }
  ],
  giftsSent: 11,
  giftsReceived: 6,
  isOnline: false,
  stats: {
    skywars: SkyWars { },
    bedwars: BedWars { },
    uhc: UHC { },
    speedUHC: SpeedUHC { },
    murdermystery: MurderMystery { },
    duels: Duels { },
    crazywalls: CrazyWalls { },
    buildbattle: BuildBattle { },
    megawalls: MegaWalls { },
    copsandcrims: CopsAndCrims { },
    tntgames: TNTGames { },
    smashheroes: SmashHeroes { },
    vampirez: VampireZ { },
    blitzsg: BlitzSurvivalGames { },
    arena: ArenaBrawl { }
  }
}
```
## List of supported mini-games

• [Arena Brawl](../../src/structures/MiniGames/ArenaBrawl.js) <br>
• [BedWars](../../src/structures/MiniGames/BedWars.js) <br>
• [Blitz Survival Games](../../src/structures/MiniGames/BlitzSurvivalGames.js) <br>
• [Build Battle](../../src/structures/MiniGames/BuildBattle.js) <br>
• [Cops And Crims](../../src/structures/MiniGames/CopsAndCrims.js) <br>
• [Crazy Walls](../../src/structures/MiniGames/CrazyWalls.js) <br>
• [Duels](../../src/structures/MiniGames/Duels.js) <br>
• [Mega Walls](../../src/structures/MiniGames/MegaWalls.js) <br>
• [Murder Mystery](../../src/structures/MiniGames/MurderMystery.js) <br>
• [SkyWars](../../src/structures/MiniGames/SkyWars.js) <br>
• [Smash Heroes](../../src/structures/MiniGames/SmashHeroes.js) <br>
• [Speed UHC](../../src/structures/MiniGames/SpeedUHC.js) <br>
• [TNT Games](../../src/structures/MiniGames/TNTGames.js) <br>
• [UHC](../../src/structures/MiniGames/UHC.js) <br>
• [VampireZ](../../src/structures/MiniGames/VampireZ.js)