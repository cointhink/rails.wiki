# Overview of v1 API

The API has a REST interface for common queries, and a JSONRPC endpoint for more complex operations.

# JSON-RPC
Post a json document to the base url and get a json document in return. 
See http://www.jsonrpc.org/specification#examples

Endpoint url: https://cointhink.com/api/v0/jsonrpc

Usage example:
```
$ curl -X POST -d '{"jsonrpc":"2.0","method":"arbitrage"}' https://cointhink.com/api/v0/jsonrpc
{"jsonrpc":"2.0","id":"a1642274-5b56-4532-8773-b0a2b583b5da",
 "result":{"cache":"2013-05-01T20:45:06+00:00",
 "snapshot":{"id":23452,"date":"2013-05-01T20:40:04+00:00"},
 "exchanges":{"bitstamp":"usd/btc","mtgox":"usd/btc","campbx":"usd/btc","btce":"usd/btc"},
 "balance_in":{"amount":39.72,"currency":"usd"},
 "balance_out":{"amount":40.42,"currency":"usd"}}
}
```


# Methods

## Arbitrage

Input
### exchanges: a list of exchange names to include in the arbitrage calculation. (default: all active exchanges)
### currency: currency to use for buying and selling BTC (default USD)

```
{
  "jsonrpc" : "2.0",
  "method"  : "arbitrage",
  "params"  : { "exchanges": ["mtgox", "btce", "bitstamp"],
                "currency": "usd" }
}
```

Output
```
{ 
  "jsonrpc" : "2.0"
  "result"  : { "exchanges": [{"mtgox": ["usd/btc","btc/usd"]}, 
                               "btce": ["usd/btc","btc/usd"],
                               "bitfloor": ["usd/btc","btc/usd"]},
                "snapshot": {"id": "12bu32", date: "2013-03-02T12:12:10Z"},
                "balance_in": {"amount": 2549.99, "currency": "usd"},
                "balance_out": {"amount": 2626.78, "currency": "usd"},
                "trades" : [ 
                  { exchange: "btce", market: "usd/btc", action: "buy", 
                    in: {amount: 40.0, currency: "btc"}, 
                    price: {amount: 15.5, currency: "usd"}, 
                    out: {amount: 150, currency: "usd"} }
                ] }
}
```

# REST (in development)

Base URL https://cointhink.com/api/v1

## Arbitrage

https://cointhink.com/api/v1/arbitrage/mtgox/btce/bitfloor

Path: /arbitrage/<exchange_1>/<exchange_2>/...

Description: Calculate the arbitrage opportunity between the given exchanges. At least two exchanges are required.

## Order book set
Example: https://cointhink.com/api/v1/orderbookset/12bue4

Path: /orderbookset/<id>

Description: Retrieve the set of orderbooks for the given id, or the most recent orderbook set if no <id> is given.


## Exchanges

https://cointhink.com/api/v1/exchanges

Path: /exchanges

Description: Return a list of bitcoin exchanges known. This list includes each exchange's short-name for use with other API method calls.

