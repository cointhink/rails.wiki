# Overview

The API is based on jsonrpc v2.0. Post a json document to the base url and get a json document in return.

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