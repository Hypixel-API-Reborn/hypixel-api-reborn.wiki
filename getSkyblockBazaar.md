## Description
Returns list of products as Array of [Product](https://github.com/StavZ/hypixel-api-reborn/blob/master/src/structures/SkyBlock/Bazzar/Product.js) <br>
<br>
• [Order](https://github.com/StavZ/hypixel-api-reborn/blob/master/src/structures/SkyBlock/Bazzar/Order.js)

## Parameters
*none*

## Example

```js
hypixel.getSkyblockBazaar().then((products) => {
  // if an error occurred while fetching data
  if (products.error) return console.log(products.error);
  console.log(products)
}).catch(e => {
  // if an error occurred (e.g. Invalid API key, Connection Timed Out)
  console.log(e);
})
```

## Example response
```js
[
  Product {
    productId: 'ENCHANTED_COCOA',
    sellSummary: [
      [Order], [Order], [Order],
      [Order], [Order], [Order],
      [Order], [Order], [Order],
      [Order], [Order], [Order],
      [Order], [Order], [Order],
      [Order], [Order], [Order],
      [Order], [Order], [Order],
      [Order]
    ],
    buySummary: [
      [Order], [Order], [Order], [Order],
      [Order], [Order], [Order], [Order],
      [Order], [Order], [Order], [Order],
      [Order], [Order], [Order], [Order],
      [Order], [Order], [Order], [Order],
      [Order], [Order], [Order], [Order],
      [Order], [Order], [Order], [Order],
      [Order], [Order]
    ],
    status: {
      sellPrice: 598.64,
      buyPrice: 632.62,
      sellVolume: 3546161,
      buyVolume: 447936,
      sellMovingWeek: 3676416,
      buyMovingWeek: 1847173,
      sellOrders: 667,
      buyOrders: 581
    }
  },
  Product {
    productId: 'CARROT_BAIT',
    sellSummary: [
      [Order], [Order], [Order],
      [Order], [Order], [Order],
      [Order], [Order], [Order],
      [Order], [Order], [Order],
      [Order], [Order], [Order],
      [Order], [Order], [Order],
      [Order], [Order], [Order]
    ],
    buySummary: [
      [Order], [Order], [Order],
      [Order], [Order], [Order],
      [Order], [Order], [Order],
      [Order], [Order], [Order],
      [Order], [Order], [Order],
      [Order], [Order], [Order],
      [Order], [Order], [Order],
      [Order], [Order], [Order],
      [Order], [Order]
    ],
    status: {
      sellPrice: 38.28,
      buyPrice: 56.82,
      sellVolume: 2855029,
      buyVolume: 516347,
      sellMovingWeek: 1983452,
      buyMovingWeek: 2307596,
      sellOrders: 362,
      buyOrders: 459
    }
  },
  Product {
    productId: 'SEEDS',
    sellSummary: [ [Order], [Order], [Order], [Order] ],
    buySummary: [
      [Order], [Order], [Order],
      [Order], [Order], [Order],
      [Order], [Order], [Order],
      [Order], [Order], [Order],
      [Order], [Order], [Order],
      [Order], [Order], [Order],
      [Order]
    ],
    status: {
      sellPrice: 0.3,
      buyPrice: 0.6,
      sellVolume: 9042475,
      buyVolume: 6282400,
      sellMovingWeek: 66819413,
      buyMovingWeek: 12658779,
      sellOrders: 180,
      buyOrders: 773
    }
  },
  Product {
    productId: 'ENCHANTED_LEATHER',
    sellSummary: [
      [Order], [Order], [Order], [Order],
      [Order], [Order], [Order], [Order],
      [Order], [Order], [Order], [Order],
      [Order], [Order], [Order], [Order],
      [Order], [Order], [Order], [Order],
      [Order], [Order], [Order], [Order],
      [Order], [Order], [Order], [Order],
      [Order], [Order]
    ],
    buySummary: [
      [Order], [Order], [Order], [Order],
      [Order], [Order], [Order], [Order],
      [Order], [Order], [Order], [Order],
      [Order], [Order], [Order], [Order],
      [Order], [Order], [Order], [Order],
      [Order], [Order], [Order], [Order],
      [Order], [Order], [Order], [Order],
      [Order], [Order]
    ],
    status: {
      sellPrice: 6874.58,
      buyPrice: 7234.73,
      sellVolume: 1138262,
      buyVolume: 55499,
      sellMovingWeek: 457423,
      buyMovingWeek: 449735,
      sellOrders: 1055,
      buyOrders: 179
    }
  },
  Product {
    productId: 'ENCHANTED_SPONGE',
    sellSummary: [
      [Order], [Order], [Order],
      [Order], [Order], [Order],
      [Order], [Order], [Order],
      [Order], [Order], [Order],
      [Order], [Order], [Order],
      [Order], [Order]
    ],
    buySummary: [
      [Order], [Order], [Order], [Order],
      [Order], [Order], [Order], [Order],
      [Order], [Order], [Order], [Order],
      [Order], [Order], [Order], [Order],
      [Order], [Order], [Order], [Order],
      [Order], [Order], [Order], [Order],
      [Order], [Order], [Order], [Order],
      [Order], [Order]
    ],
    status: {
      sellPrice: 4090.5,
      buyPrice: 4743.3,
      sellVolume: 745160,
      buyVolume: 8006,
      sellMovingWeek: 149361,
      buyMovingWeek: 136070,
      sellOrders: 890,
      buyOrders: 120
    }
  },
  ...
]