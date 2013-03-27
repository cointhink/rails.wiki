# Overview of v1 API

The API has a REST interface for common queries, and a JSONRPC interface for more complex operations.

# JSON-RPC
Post a json document to the base url and get a json document in return. 
See http://www.jsonrpc.org/specification#examples

Base url: https://cointhink.com/api/v0/jsonrpc

# Methods

## Arbitrage

Input
### exchanges: an array of strings for each exchange to consider
### currency: currency to use for buying and selling BTC

```
{
  "jsonrpc" : "2.0",
  "method"  : "arbitrage",
  "params"  : { "exchanges": ["mtgox", "btce", "bitfloor"],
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

