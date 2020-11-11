dev环境: url: https://dev-bqmex-bq-front-app.bqmex.com/v1/quotation/tickers
prod环境: 

Response
{ 
"date":"1410431279", 
"ticker":[

{  "symbol":"ltc_usdt",  "buy":"33.15",  "high":"34.15",  "last":"33.15",  "low":"32.05",  "sell":"33.16",  "change":"4.5" "vol":"10532696.39199642"  }
,

{  "symbol":"btc_usdt",  "buy":"33.15",  "high":"34.15",  "last":"33.15",  "low":"32.05",  "sell":"33.16",  "change":"-4.5" "vol":"10532696.39199642"  }
] 
} 
返回值说明
date: 返回数据时服务器时间 (秒为单位)
symbol: 交易对（交易对1简称_交易对2简称） 
buy: 买一价 
high: 最高价 
last: 最新成交价 
low: 最低价 
sell: 卖一价 
vol: 成交量(最近的24小时)
change:涨跌幅(最新价-当天开盘价)/当天开盘价 * 100