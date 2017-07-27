# 请求说明


1. 访问地址

| 访问地址 | 适用站点 |适用交易对 |
|----|----|----|
| wss://api.huobi.com/ws | 火币主站 huobi.com  | BTC/CNY, LTC/CNY |
| wss://be.huobi.com/ws|火币主站 huobi.com| ETH/CNY, ETC/CNY |
| wss://api.huobi.pro/ws|火币PRO huobi.pro| ETH/BTC, LTC/BTC, ETC/BTC, BCC/BTC  |

2. WebSocket API 返回的所有数据都进行了 GZIP 压缩，需要 client 在收到数据之后解压，推荐使用pako。（[pako](https://github.com/nodeca/pako) 是一个支持压缩和解压 GZIP 的库）
3. [ws](https://github.com/websockets/ws) 是 Node.js 下的 WebSocket 库。
4. 关于心跳：WebSocket API 支持双向心跳，无论是 Server 还是 Client 都可以发起 `ping` message，对方返回 `pong` message。

WebSocket Server 发送心跳：
```
{"ping": 18212558000}
```
 WebSocket Client 应该返回：
```
 {"pong": 18212558000}
```
注：返回的数据里面的 `"pong"` 的值为收到的 `"ping"` 的值
注：WebSocket Client 和 WebSocket Server 建立连接之后，WebSocket Server 每隔 `5s`（这个频率可能会变化） 会向 WebSocket Client 发起一次心跳，WebSocket Client 忽略心跳2次后，WebSocket Server 将会主动断开连接。


WebSocket Client 发送心跳：
```
{"ping": 18212553000}
```
注：发送的 message 里面，"ping" 的值必须为 Long 类型，否则返回错误信息：
```
{
  "ts": 1492420473027,
  "status": "error",
  "err-code": "bad-request",
  "err-msg": "invalid ping"
}
```

WebSocket Server 会返回：
```
{"pong": 18212553000}
```
注：返回的数据里面的 `"pong"` 的值为收到的 `"ping"` 的值

5. topic 格式

订阅数据和请求数据都要使用 `topic`，`topic` 的语法如下：

| topic 类型      | topic 语法                     | 描述                                       |
| ------------- | ---------------------------- | ---------------------------------------- |
| KLine         | market.$symbol.kline.$period | $period 可选值：{ 1min, 5min, 15min, 30min, 60min, 1day, 1mon, 1week, 1year } |
| Market Depth  | market.$symbol.depth.$type   | $type 可选值：{ step0, step1, step2, step3, step4, step5 } （合并深度0-5）；step0时，不合并深度|
| Trade Detail  | market.$symbol.trade.detail  |                                          |
| Market Detail | market.$symbol.detail        |                                          |

* `$symbol` 为币种，可选值： { btccny, ethcny, ltccny, etccny, ethbtc, ltcbtc, etcbtc, bccbtc }
* 用户选择“合并深度”时，一定报价精度内的市场挂单将予以合并显示。合并深度仅改变显示方式，不改变实际成交价格。