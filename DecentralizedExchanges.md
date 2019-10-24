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

https://docs.ddex.io/

### Market List
$ curl https://api.ddex.io/v4/markets|jq .data.markets

### Market orderbook
$ curl https://api.ddex.io/v4/markets/ETH-USDT/orderbook'?level=3' |jq .data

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

```
0.08480726 ETH_WBTC
8.118060727406349975 USDC_ETH
11.84373821 ETH_IDXM
30.229519864341711621 DAI_ETH
89.999999 ETH_CS
101.095762041 ETH_INS
133.445707162496211994 TUSD_ETH
...
1000000 ETH_FACE
1204242.227268672373695015 ETH_XBASE
1706862.0632114 ETH_DAG
2097691.9207490566 ETH_CNN
2200000 ETH_NPXS
2571295.2240205 ETH_XDB
3096900 ETH_EXRN
4516454.089579612571866362 ETH_FXC
4677541.316795513338504147 ETH_RSR
5995771.730851411 ETH_PMNT
6260921.759536377152732818 ETH_XDCE
8428131.084383101045446699 ETH_RLX
28651049 ETH_HAND
34384557.752632473098127063 ETH_TFB
42688670.104577557700084048 ETH_NTK2
336864084.619647952457268377 ETH_ZEON
401296523.147073041616269143 ETH_KAPP
666000000 ETH_CYFM
```
