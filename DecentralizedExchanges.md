## radarrelay.com (oct 2019)

https://developers.radarrelay.com/api/feed-api/markets
### Market List
$ curl https://api.radarrelay.com/v2/markets/|jq

### Market orderbook
$ curl https://api.radarrelay.com/v2/markets/weth-dai/book|jq


## ddex.io (oct 2019)

### Market List
$ curl https://api.ddex.io/v4/markets|jq .data.markets

### Market orderbook
$ curl https://api.ddex.io/v4/markets/ETH-USDT/orderbook|jq .data

## idex.market (mar 2018)

```
$ curl -d '' https://api.idex.market/returnTicker|jq .
{  "DAI_LST": { ...
```

```
$ curl -d '{"selectedMarket":"ETH", "tradeForMarket":"SAN"}' -H 'Content-Type: application/json' https://api.idex.market/returnOrderBookForMarket | jq .
100  8179  100  8131  100    48  14719     86 --:--:-- --:--:-- --:--:-- 14703
[  {   "id": 2195604,  "tokenBuy": "0x0000000000000000000000000000000000000000", ...
```

