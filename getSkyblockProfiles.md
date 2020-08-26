## Description
Returns player's skyblock profiles as Array of [SkyblockProfile](https://github.com/StavZ/hypixel-api-reborn/blob/master/src/structures/SkyblockProfile.js) <br>
<br>
• [Skyblock Member](https://github.com/StavZ/hypixel-api-reborn/blob/master/src/structures/SkyBlock/SkyblockMember.js) <br>
• [Skyblock Armor](https://github.com/StavZ/hypixel-api-reborn/blob/master/src/structures/SkyBlock/SkyblockArmor.js) <br>
• [Skyblock Item](https://github.com/StavZ/hypixel-api-reborn/blob/master/src/structures/SkyBlock/SkyblockItem.js) <br>

## Parameters
• Player's UUID

## Example

```js
hypixel.getSkyblockProfiles('52d9a36f66ce4cdf9a56ad9724ae9fb4').then((profiles) => {
  // if an error occurred while fetching data (e.g. Player does not exist, Malformed UUID)
  if (profiles.error) return console.log(profiles.error);
  console.log(profiles)
  console.log(profiles[0].members[0])
}).catch(e => {
  // if an error occurred (e.g. Invalid API key)
  console.log(e);
})
```

## Example response
```js
[
  SkyblockProfile {
    profileId: '65feab38f8434631b77d616bb40e1987',
    profileName: 'Lime',
    members: [ [SkyblockMember] ]
  },
  SkyblockProfile {
    profileId: '1e585237439b4eb78d53e33c65c8edaf',
    profileName: 'Cucumber',
    members: [ [SkyblockMember] ]
  }
]

// Skyblock Member
SkyblockMember {
  uuid: '52d9a36f66ce4cdf9a56ad9724ae9fb4',
  firstJoin: 1560352500017,
  lastSave: 1595579678838,
  getArmor: [AsyncFunction],
  fairySouls: 14,
  skills: {
    taming: { xp: 0, level: 0, xpCurrent: 0, xpForNext: 50, progress: 0 },
    farming: {
      xp: 4559.6800000000085,
      level: 8,
      maxLevel: 50,
      xpCurrent: 134,
      xpForNext: 2000,
      progress: 7
    },
    mining: {
      xp: 3161.4600000000028,
      level: 7,
      maxLevel: 50,
      xpCurrent: 236,
      xpForNext: 1500,
      progress: 16
    },
    combat: {
      xp: 635,
      level: 3,
      maxLevel: 50,
      xpCurrent: 260,
      xpForNext: 300,
      progress: 87
    },
    foraging: {
      xp: 1723,
      level: 5,
      maxLevel: 50,
      xpCurrent: 548,
      xpForNext: 750,
      progress: 73
    },
    fishing: { xp: 0, level: 0, xpCurrent: 0, xpForNext: 50, progress: 0 },
    enchanting: {
      xp: 100,
      level: 1,
      maxLevel: 50,
      xpCurrent: 50,
      xpForNext: 125,
      progress: 40
    },
    alchemy: { xp: 0, level: 0, xpCurrent: 0, xpForNext: 50, progress: 0 },
    carpentry: {
      xp: 79.75200000000002,
      level: 1,
      maxLevel: 50,
      xpCurrent: 29,
      xpForNext: 125,
      progress: 23
    },
    runecrafting: { xp: 0, level: 0, xpCurrent: 0, xpForNext: 50, progress: 0 }
  },
  collections: {
    LOG: 19,
    SEEDS: 5482,
    COBBLESTONE: 5438,
    COAL: 92,
    CARROT_ITEM: 1185,
    ROTTEN_FLESH: 38,
    'LOG:2': 84,
    'LOG:1': 2,
    'LOG_2:1': 69,
    WHEAT: 6015,
    IRON_INGOT: 118,
    GOLD_INGOT: 52,
    SULPHUR: 2,
    'INK_SACK:4': 37,
    REDSTONE: 66,
    SPIDER_EYE: 1,
    STRING: 1,
    BONE: 14,
    ENDER_PEARL: 1,
    MELON: 70,
    PUMPKIN: 6,
    POTATO_ITEM: 74,
    PORK: 15,
    FEATHER: 8,
    RAW_CHICKEN: 8,
    MUTTON: 31,
    SUGAR_CANE: 25,
    RABBIT: 14,
    MUSHROOM_COLLECTION: 63,
    LEATHER: 11
  },
  getEnderChest: [AsyncFunction],
  getInventory: [AsyncFunction],
  stats: {
    purse: 1475,
    kills: 137,
    deaths: 13,
    highest_crit_damage: 2259.52,
    highest_critical_damage: 60.2,
    gifts_given: 0,
    gifts_received: 2
  }
}
```