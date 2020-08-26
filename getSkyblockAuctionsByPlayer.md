## Description
Returns list of player's auctions as Array of [Auction](https://github.com/StavZ/hypixel-api-reborn/blob/master/src/structures/SkyBlock/Auctions/Auction.js) <br>

## Parameters
• Player's UUID

## Example
```js
hypixel.getSkyblockAuctionsByPlayer('fd442403ab6c4406adf130eae59f6ab7').then((auctions) => {
  // if an error occurred while fetching data
  if (auctions.error) return console.log(auctions.error);
  console.log(auctions)
}).catch(e => {
  // if an error occurred (e.g. Invalid API key, Connection Timed Out)
  console.log(e);
})
```

## Example response
```js
[
  Auction {
    auctionId: 'ec7539db21014348bc077553c888554d',
    auctioneerUuid: 'fd442403ab6c4406adf130eae59f6ab7',
    coop: [ 'fd442403ab6c4406adf130eae59f6ab7' ],
    auctionStart: 1598427883945,
    auctionEnd: 1598449483945,
    item: 'Fierce Ember Helmet',
    itemLore: 'Strength: +8 (Fierce +8)\n' +
      'Crit Chance: +5% (Fierce +5%)\n' +
      'Crit Damage: +14% (Fierce +14%)\n' +
      '\n' +
      'Health: +115 HP\n' +
      'Defense: +50\n' +
      'Intelligence: +5\n' +
      '\n' +
      'Aqua Affinity I\n' +
      'Increases your underwater mining\n' +
      'rate.\n' +
      'Growth V\n' +
      'Grants +75 ❤ Health.\n' +
      'Protection V\n' +
      'Grants +15 ❈ Defense.\n' +
      'Respiration III\n' +
      'Extends your underwater\n' +
      'breathing time by 45s.\n' +
      '\n' +
      'Full Set Bonus: Nether Lord\n' +
      'Obsidian will be created below\n' +
      'you when walking on Lava. Also\n' +
      'increases the chance of Nether\n' +
      'monsters dropping an item by\n' +
      '20%. Wearing this full set will\n' +
      'also prevent you from taking\n' +
      'Lava and Fire Damage.\n' +
      '\n' +
      'EPIC HELMET',
    startingBid: 60000,
    highestBid: 0,
    bids: [],
    claimed: false,
    claimedBidders: [],
    bin: true
  },
  Auction {
    auctionId: '27781bc8e9de4f579b3f1afbf818b678',
    auctioneerUuid: 'fd442403ab6c4406adf130eae59f6ab7',
    coop: [ 'fd442403ab6c4406adf130eae59f6ab7' ],
    auctionStart: 1598439912201,
    auctionEnd: 1598461512201,
    item: 'Enchanted Book',
    itemLore: 'First Strike IV\n' +
      'Increases melee damage dealt by\n' +
      '100% for the first hit on a\n' +
      'mob.\n' +
      'Lethality IV\n' +
      'Reduces the armor of your target\n' +
      'by 4.0% for 8 seconds\n' +
      'each time you hit them with\n' +
      'melee. Stacks up to 5 times.\n' +
      '\n' +
      'Use this on an item in an Anvil\n' +
      'to apply it!\n' +
      '\n' +
      'COMMON',
    startingBid: 85000,
    highestBid: 0,
    bids: [],
    claimed: false,
    claimedBidders: [],
    bin: true
  }
]
```