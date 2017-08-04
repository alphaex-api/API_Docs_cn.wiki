##  请求说明

1. 访问地址

| 访问地址 | 适用站点 | 适用功能 | 适用交易对 |
|----|----|----|----|
| https://be.huobi.com/market|火币主站 huobi.com | 行情 | ETH/CNY, ETC/CNY |
| https://be.huobi.com/v1|火币主站 huobi.com| 交易、提币 | 同上 |
| https://api.huobi.pro/market|火币PRO huobi.pro| 行情 | ETH/BTC, LTC/BTC, ETC/BTC, BCC/BTC  |
| https://api.huobi.pro/v1|火币PRO huobi.pro| 交易、提币 | 同上  |

```
* 请务必设置user agent为 
'User-Agent': 'Mozilla/5.0 (Windows NT 6.1; WOW64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/39.0.2171.71 Safari/537.36'
```

2. POST请求头信息中必须声明 Content-Type:application/json。

```* 汉语用户建议设置 Accept-Language:zh-cn```

3. 所有请求参数请按照 API 说明进行参数封装。
4. 将封装好参数的 API 请求通过 POST 或 GET 的方式提交到服务器。
5. 火币网处理请求，并返回相应的 JSON 格式结果。
6. 请使用 https 请求。
7. 限制频率（每个接口，只针对交易api，行情api不限制）为10秒100次。

```huobi.com与huobi.pro两个域名的访问次数分别统计```

8. 下单交易方法调用顺序:  创建新的订单方法->执行订单方法。
9. 申请提币方法调用顺序:  申请提现方法->确认提现方法。
10. 查询余额方法调用顺序：查询当前用户的所有账户->查询指定账户的余额
11. 资金密码和二次验证可能会对API交易造成影响。