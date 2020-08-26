## Description
Returns list of auctions as Array of [Auction](https://github.com/StavZ/hypixel-api-reborn/blob/master/src/structures/SkyBlock/Auctions/Auction.js) <br>

## Parameters
• Page number (optional)

## Example

```js
hypixel.getSkyblockAuctions().then((auctions) => {
  // if an error occurred while fetching data
  if (auctions.error) return console.log(auctions.error);
  console.log(auctions)
}).catch(e => {
  // if an error occurred (e.g. Invalid API key, Connection Timed Out)
  console.log(e);
})
// get auctions by page
hypixel.getSkyblockAuctions(10).then((auctions) => {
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
    auctionId: '4bb7fc05f9374991ac02a2b5f766c191',
    auctioneerUuid: '838570a0f5464227ad9fc25f3985c606',
    coop: [
      'a8a9970541ca4f609f7ece3da34edf29',
      '838570a0f5464227ad9fc25f3985c606',
      '836a3dcf305c44d1b0336311f8d8b6fb'
    ],
    auctionStart: 1598389888869,
    auctionEnd: 1598562688869,
    item: '[Lvl 1] Blue Whale',
    itemLore: 'Fishing Pet\n' +
      '\n' +
      'Health: +2\n' +
      '\n' +
      'Ingest\n' +
      'All potions heal +1❤\n' +
      '\n' +
      'Right-click to add this pet to\n' +
      'your pet menu!\n' +
      '\n' +
      'UNCOMMON',
    startingBid: 99999,
    highestBid: 0,
    bids: [],
    claimed: false,
    claimedBidders: [],
    bin: true
  },
  Auction {
    auctionId: 'cf67f2d2fb994d0490185493fc572f6b',
    auctioneerUuid: '51dcbeef54a5405f9caaadca47da48d9',
    coop: [
      '6ae3a8b24d884f0fb48b935f975be7da',
      '51dcbeef54a5405f9caaadca47da48d9',
      '8765c378b9ce44818ca40d6772ffc615'
    ],
    auctionStart: 1598417863014,
    auctionEnd: 1598504263014,
    item: 'Fishing Exp Boost',
    itemLore: 'Consumed on use\n' +
      '\n' +
      'Pet items can boost pets in\n' +
      'various ways but pets can only\n' +
      'hold 1 item at a time so choose\n' +
      'wisely!\n' +
      '\n' +
      'Gives +30% pet exp for\n' +
      'Fishing\n' +
      '\n' +
      'Right click on your pet to\n' +
      'give it this item!\n' +
      '\n' +
      'UNCOMMON PET ITEM',
    startingBid: 150000,
    highestBid: 0,
    bids: [],
    claimed: false,
    claimedBidders: [],
    bin: true
  },
  Auction {
    auctionId: 'e20a68fa12d84eb9ab21edfaf6eb5b3a',
    auctioneerUuid: 'f177b07cfe0f412f93c000a8511950a5',
    coop: [
      '9cc9b026301a490eab04a2a87c0e8459',
      'a0b8cbcf1ba84a59b5f4874ea4a44866',
      'f177b07cfe0f412f93c000a8511950a5'
    ],
    auctionStart: 1598420389133,
    auctionEnd: 1598441989133,
    item: 'Travel Scroll to The Park',
    itemLore: 'Consume this item to add its\n' +
      'destination to your fast travel\n' +
      'options.\n' +
      '\n' +
      'Island: The Park\n' +
      'Teleport: Spawn\n' +
      '\n' +
      'RARE TRAVEL SCROLL',
    startingBid: 397999,
    highestBid: 0,
    bids: [],
    claimed: false,
    claimedBidders: [],
    bin: true
  },
  Auction {
    auctionId: 'bafe4778146e42eb93b0fd536ea6aba4',
    auctioneerUuid: '6dd5e3ea79c14ae5b9f83dfafdfb089f',
    coop: [ '6dd5e3ea79c14ae5b9f83dfafdfb089f' ],
    auctionStart: 1598418439719,
    auctionEnd: 1598440039719,
    item: 'Cookie',
    itemLore: 'COMMON',
    startingBid: 1,
    highestBid: 1,
    bids: [ [Bid] ],
    claimed: false,
    claimedBidders: [],
    bin: false
  },
  ...
]
```