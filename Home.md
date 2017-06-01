
# WebSocket行情API(支持BTC、LTC、ETH)

* [WebSocket API简介](https://github.com/huobiapi/ETH_Trade/wiki/WS_introduction)<br>
* [请求说明](https://github.com/huobiapi/ETH_Trade/wiki/WS_request)<br>
* [API Reference](https://github.com/huobiapi/ETH_Trade/wiki/WS_api_reference)<br>
* [错误代码](https://github.com/huobiapi/ETH_Trade/wiki/WS_error_code)<br>
* [代码示例](https://github.com/huobiapi/ETH_Trade)<br>

# ETH交易API

## REST API
* [REST API 简介](https://github.com/huobiapi/ETH_Trade/wiki/REST_introduction)<br>
* [签名认证](https://github.com/huobiapi/ETH_Trade/wiki/REST_authentication)<br>
* [请求说明](https://github.com/huobiapi/ETH_Trade/wiki/REST_request)<br>
* [API Reference](https://github.com/huobiapi/ETH_Trade/wiki/REST_api_reference)<br>
* [错误代码](https://github.com/huobiapi/ETH_Trade/wiki/REST_error_code)<br>
* [代码示例](https://github.com/huobiapi/ETH_Trade)<br>

# BTC、LTC行情、交易API

## REST API

### 简介
* 请求过程 [`Trade-API-Method`](REST-Trade-API-Method)<br>
* 代码示例 [`Code-Instance`](REST-Code-Instance)<br>
* 错误代码 [`Error-Code`](REST-Error-Code)<br>
* 获取访问密钥 [`Create-Access-Key`](Create-REST-Trade-API-Access-Key)<br>

### REST交易API
* 获取个人资产信息 [`get_account_info`](REST-get_account_info)<br>
* 获取所有正在进行的委托 [`get_orders`](REST-get_orders)<br>
* 获取委托详情 [`order_info`](REST-order_info)<br>
* 买入 [`buy`](REST-buy)<br>
* 卖出 [`sell`](REST-sell)<br>
* 买入(市价单) [`buy_market`](REST-buy_market)<br>
* 卖出(市价单) [`sell_market`](REST-sell_market)<br>
* 取消委托单 [`cancel_order`](REST-cancel_order)<br>
* 查询个人最新10条成交订单 [`get_new_deal_orders`](REST-get_new_deal_orders)<br>
* 根据trade_id查询oder_id [`get_order_id_by_trade_id`](REST-get_order_id_by_trade_id)<br>
* 提币BTC/LTC [`withdraw_coin`](REST-withdraw_coin)<br>
* 取消提币BTC/LTC [`cancel_withdraw_coin`](REST-cancel_withdraw_coin)<br>
* 查询提币BTC/LTC [`get_withdraw_coin_result`](REST-get_withdraw_coin_result)<br> 
* 账户内转账[`transfer`](REST-transfer)<br> 
* 申请杠杆 [`loan`](REST-loan)<br>
* 归还杠杆 [`repayment`](REST-repayment)<br>
* 查询可申请杠杆额度 [`get_loan_available`](REST-get_loan_available)<br>
* 查询杠杆列表 [`get_loans`](REST-get_loans)<br>

### REST行情API
* 分时行情图 [`Interval`](REST-Interval)<br>
* 实时行情图 [`Candlestick-Chart`](REST-Candlestick-Chart)<br>
* 买卖盘和实时成交数据 [`Order-Book-and-TAS`](REST-Order-Book-and-TAS)<br>
