# Overview of v1 API

The API has some REST URLs for common queries, and a JSONRPC interface for more complex operations.

# REST

Base URL https://cointhink.com/api/v1

## Arbitrage

https://cointhink.com/api/v1/arbitrage/mtgox/btce/bitfloor

Path: /arbitrage/<exchange_1>/<exchange_2>/...

Description: Calculate the arbitrage opportunity between the given exchanges. At least two exchanges are required.

# JSON-RPC
Post a json document to the base url and get a json document in return.

Base url: https://cointhink.com/api/v1/jsonrpc

# Methods

## Arbitrage

Input
```
{
  "jsonrpc" : "2.0",
  "method"  : "arbitrage",
  "params"  : { "markets": ["mtgox", "btce", "bitfloor"] }
}
```

Output
```
{ 
  "jsonrpc" : "2.0"
  "result"  : { "markets": ["mtgox", "btce", "bitfloor"],
                "order_book": {"id": "12bu32", date: "2013-03-02T12:12:10Z"},
                "trades" : [ 
                  { market: "btce", action: "buy", 
                    amount: {amount: 40.0, currency: "btc"}, 
                    value: {amount: 15.5, currency: "usd"}, 
                    out: {amount: 150, currency: "usd"} }
                ] }
}
```