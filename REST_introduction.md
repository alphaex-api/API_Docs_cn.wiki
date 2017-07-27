## REST API (新)简介

火币为用户提供了一套全新的API，可以帮用户快速接入货币主站(huobi.com)和火币PRO站(huobi.pro)的交易系统，实现程序化交易。

| 访问地址 | 适用站点 | 适用功能 | 适用交易对 |
|----|----|----|----|
| https://be.huobi.com/market|火币主站 huobi.com | 行情 | ETH/CNY, ETC/CNY |
| https://be.huobi.com/v1|火币主站 huobi.com| 交易、提币 | 同上 |
| https://api.huobi.pro/market|火币PRO huobi.pro| 行情 | ETH/BTC, LTC/BTC, ETC/BTC, BCC/BTC  |
| https://api.huobi.pro/v1|火币PRO huobi.pro| 交易、提币 | 同上  |

通过API可以实现以下功能：

- 市场行情信息查询（K线、深度、实时成交、24小时行情）
- 账户资产信息查询
- 下单、撤单操作 
- 订单信息查询
  所有请求基于 HTTPS 协议。在使用中如果遇到问题，请加技术讨论 QQ 群: 火币网API交流群(1) 374837782(已满) 火币网API交流群(2) 339350262，我们将尽力帮您答疑解惑。

