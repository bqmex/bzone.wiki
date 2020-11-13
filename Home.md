* dev环境: url: [https://prod-bqmex-bq-front-app.bqmex.com/v1/quotation/tickers](https://prod-bqmex-bq-front-app.bqmex.com/v1/quotation/tickers)
* prod环境: URL：[https://prod-bqmex-bq-front-app.bqmex.com/v1/quotation/tickers](https://prod-bqmex-bq-front-app.bqmex.com/v1/quotation/tickers)

Response
```
{
    "date": "1605079986",
    "ticker": [
        {
            "symbol": "btc_usdt",
            "buy": "15401.79",
            "high": "15401.79",
            "last": "15401.79",
            "low": "15401.77",
            "sell": "15401.79",
            "change": "1.54",
            "vol": "91490619.2"
        },
        {
            "symbol": "eth_usdt",
            "buy": "461.89",
            "high": "461.91",
            "last": "461.89",
            "low": "461.87",
            "sell": "461.89",
            "change": "4.22",
            "vol": "96495279.63"
        }
    ]
} 
```
返回值说明
* date: 返回数据时服务器时间 (秒为单位)
* symbol: 交易对（交易对1简称_交易对2简称） 
* buy: 买一价 
* high: 最高价 
* last: 最新成交价 
* low: 最低价 
* sell: 卖一价 
* vol: 成交量(最近的24小时)
* change:涨跌幅(最新价-当天开盘价)/当天开盘价 * 100