## radarrelay.com (oct 2019)

https://developers.radarrelay.com/api/feed-api/markets
### Market List
$ curl https://api.radarrelay.com/v2/markets/|jq

### Market orderbook
$ curl https://api.radarrelay.com/v2/markets/weth-dai/book|jq

### Orderbooks
```
$ for pair in `curl https://api.radarrelay.com/v2/markets/|jq -r '.[]| .id'`;do echo -n "$pair "; curl "https://api.radarrelay.com/v2/markets/$pair/stats"|jq -r .volume24Hour; done 
```

```
0.0008925 ZRX-WETH
0.014023547991542285 BAT-WETH
1.29775852186389 LPT-WETH
73.55283665076205 MKR-WETH
470 MKR-DAI
1331.028293028459 USDC-WETH
130460.58474380594 USDC-DAI
701820.9769726633 WETH-DAI
```

## ddex.io (oct 2019)

### Market List
$ curl https://api.ddex.io/v4/markets|jq .data.markets

### Market orderbook
$ curl https://api.ddex.io/v4/markets/ETH-USDT/orderbook|jq .data

```
$ curl https://api.ddex.io/v4/markets|jq -j '.data.markets[] |{id, quoteAssetVolume24h}'
{
  "id": "ETH-DAI",
  "quoteAssetVolume24h": "186592.534022"
}{
  "id": "ETH-USDT",
  "quoteAssetVolume24h": "34085.598566"
}                  
```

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

