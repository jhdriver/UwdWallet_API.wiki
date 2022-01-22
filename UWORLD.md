
**简介**:UWORLD_API


**HOST**:172.0.0.1


**联系人**:xxx


**Version**:1.0


**接口路径**:/uwdthird


**联系团队**:sevenx@uworldao.org

[TOC]






# 交易


## 交易记录


**接口地址**:`/uwd/queryTrx`


**请求方式**:`POST`


**请求数据类型**:`application/json`


**响应数据类型**:`*/*`


**接口描述**:


**请求参数**:


| 参数名称 | 参数说明 | in    | 是否必须 | 数据类型 | schema |
| -------- | -------- | ----- | -------- | -------- | ------ |
|address|当前用户地址|body|true|string||
|type|1:转出 2:转入 3:全部|body|true|integer||
|current||query|false|integer(int64)||
|orders[0].asc||query|false|boolean||
|orders[0].column||query|false|string||
|records||query|false|array|object|
|searchCount||query|false|boolean||
|size||query|false|integer(int64)||
|total||query|false|integer(int64)||


**响应状态**:


| 状态码 | 说明 | schema |
| -------- | -------- | ----- | 
|200|OK|QueryTrResponse|
|201|Created||
|401|Unauthorized||
|403|Forbidden||
|404|Not Found||


**响应参数**:


| 参数名称 | 参数说明 | 类型 | schema |
| -------- | -------- | ----- |----- | 
|data|交易记录|TransactionDetails对象|TransactionDetails对象|
|&emsp;&emsp;actualAmount|实际数量|number||
|&emsp;&emsp;amount|数量|number||
|&emsp;&emsp;confirmed|是否确认|string||
|&emsp;&emsp;contract||string||
|&emsp;&emsp;fee|手续费的数量|number||
|&emsp;&emsp;fees|费率|integer(int64)||
|&emsp;&emsp;from|发起地址|string||
|&emsp;&emsp;height|区块高度|integer(int64)||
|&emsp;&emsp;id||integer(int64)||
|&emsp;&emsp;nonce|交易次数|integer(int32)||
|&emsp;&emsp;note|备注|string||
|&emsp;&emsp;pubkey|公钥|string||
|&emsp;&emsp;remarks|备注|string||
|&emsp;&emsp;signature|签名字符串|string||
|&emsp;&emsp;status|状态 0未上块 1待确认 2 已确认|integer(int32)||
|&emsp;&emsp;time|时间|string(date-time)||
|&emsp;&emsp;to|转入地址|string||
|&emsp;&emsp;txhash|交易hash|string||
|&emsp;&emsp;txtype|交易类型(0 发送 1接收)|integer(int32)||
|&emsp;&emsp;type|类型 1:转出 2:转入|integer(int32)||


**响应示例**:
```javascript
{
	"data": {
		"actualAmount": 0,
		"amount": 0,
		"confirmed": "",
		"contract": "",
		"fee": 0,
		"fees": 0,
		"from": "",
		"height": 0,
		"id": 0,
		"nonce": 0,
		"note": "",
		"pubkey": "",
		"remarks": "",
		"signature": "",
		"status": 0,
		"time": "",
		"to": "",
		"txhash": "",
		"txtype": 0,
		"type": 0
	}
}
```


## 发送交易


**接口地址**:`/uwd/uwdtransaction`


**请求方式**:`POST`


**请求数据类型**:`application/json`


**响应数据类型**:`*/*`


**接口描述**:


**请求示例**:


```javascript
{
	"amount": "",
	"contract": "",
	"from": "",
	"nonce": 0,
	"note": "",
	"password": "",
	"to": ""
}
```


**请求参数**:


| 参数名称 | 参数说明 | in    | 是否必须 | 数据类型 | schema |
| -------- | -------- | ----- | -------- | -------- | ------ |
|uwdTransactionDto|uwdTransactionDto|body|true|外部调用|外部调用|
|&emsp;&emsp;amount|数量||true|string||
|&emsp;&emsp;contract|合约,默认为UWD,代币请填写自己的合约名称||false|string||
|&emsp;&emsp;from|转出地址||true|string||
|&emsp;&emsp;nonce|||false|integer(int32)||
|&emsp;&emsp;note|备注 请填写自己项目的备注||false|string||
|&emsp;&emsp;password|密码||true|string||
|&emsp;&emsp;to|接收地址||true|string||


**响应状态**:


| 状态码 | 说明 | schema |
| -------- | -------- | ----- | 
|200|OK|TransactionResponse|
|201|Created||
|401|Unauthorized||
|403|Forbidden||
|404|Not Found||


**响应参数**:


| 参数名称 | 参数说明 | 类型 | schema |
| -------- | -------- | ----- |----- | 
|data|hash|string||


**响应示例**:
```javascript
{
	"data": ""
}
```


# 区块


## 获取最新块高


**接口地址**:`/uwdforeign/getHeightLatest`


**请求方式**:`POST`


**请求数据类型**:`application/json`


**响应数据类型**:`*/*`


**接口描述**:


**请求参数**:


暂无


**响应状态**:


| 状态码 | 说明 | schema |
| -------- | -------- | ----- | 
|200|OK|响应信息主体|
|201|Created||
|401|Unauthorized||
|403|Forbidden||
|404|Not Found||


**响应参数**:


| 参数名称 | 参数说明 | 类型 | schema |
| -------- | -------- | ----- |----- | 
|code|返回标记：成功标记=200，失败标记=500|integer(int32)|integer(int32)|
|data|数据|object||
|msg|返回信息|string||


**响应示例**:
```javascript
{
	"code": 0,
	"data": {},
	"msg": ""
}
```


## 通过hash查询交易


**接口地址**:`/uwdforeign/getTransactionByHash`


**请求方式**:`POST`


**请求数据类型**:`application/json`


**响应数据类型**:`*/*`


**接口描述**:


**请求参数**:


| 参数名称 | 参数说明 | in    | 是否必须 | 数据类型 | schema |
| -------- | -------- | ----- | -------- | -------- | ------ |
|txhash|hash|query|true|string||


**响应状态**:


| 状态码 | 说明 | schema |
| -------- | -------- | ----- | 
|200|OK|GetTransactionByHashResponse|
|201|Created||
|401|Unauthorized||
|403|Forbidden||
|404|Not Found||


**响应参数**:


| 参数名称 | 参数说明 | 类型 | schema |
| -------- | -------- | ----- |----- | 
|data|区块交易详情|TransactionDetails对象|TransactionDetails对象|
|&emsp;&emsp;actualAmount|实际数量|number||
|&emsp;&emsp;amount|数量|number||
|&emsp;&emsp;confirmed|是否确认|string||
|&emsp;&emsp;contract||string||
|&emsp;&emsp;fee|手续费的数量|number||
|&emsp;&emsp;fees|费率|integer(int64)||
|&emsp;&emsp;from|发起地址|string||
|&emsp;&emsp;height|区块高度|integer(int64)||
|&emsp;&emsp;id||integer(int64)||
|&emsp;&emsp;nonce|交易次数|integer(int32)||
|&emsp;&emsp;note|备注|string||
|&emsp;&emsp;pubkey|公钥|string||
|&emsp;&emsp;remarks|备注|string||
|&emsp;&emsp;signature|签名字符串|string||
|&emsp;&emsp;status|状态 0未上块 1待确认 2 已确认|integer(int32)||
|&emsp;&emsp;time|时间|string(date-time)||
|&emsp;&emsp;to|转入地址|string||
|&emsp;&emsp;txhash|交易hash|string||
|&emsp;&emsp;txtype|交易类型(0 发送 1接收)|integer(int32)||
|&emsp;&emsp;type|类型 1:转出 2:转入|integer(int32)||


**响应示例**:
```javascript
{
	"data": {
		"actualAmount": 0,
		"amount": 0,
		"confirmed": "",
		"contract": "",
		"fee": 0,
		"fees": 0,
		"from": "",
		"height": 0,
		"id": 0,
		"nonce": 0,
		"note": "",
		"pubkey": "",
		"remarks": "",
		"signature": "",
		"status": 0,
		"time": "",
		"to": "",
		"txhash": "",
		"txtype": 0,
		"type": 0
	}
}
```


## 通过块高查询区块交易


**接口地址**:`/uwdforeign/trcList`


**请求方式**:`POST`


**请求数据类型**:`application/json`


**响应数据类型**:`*/*`


**接口描述**:


**请求示例**:


```javascript
{
	"height": 0
}
```


**请求参数**:


| 参数名称 | 参数说明 | in    | 是否必须 | 数据类型 | schema |
| -------- | -------- | ----- | -------- | -------- | ------ |
|queryTransactionDto|queryTransactionDto|body|true|通过块高查询交易记录|通过块高查询交易记录|
|&emsp;&emsp;height|块高||false|integer(int64)||


**响应状态**:


| 状态码 | 说明 | schema |
| -------- | -------- | ----- | 
|200|OK|TransactionListResponse|
|201|Created||
|401|Unauthorized||
|403|Forbidden||
|404|Not Found||


**响应参数**:


| 参数名称 | 参数说明 | 类型 | schema |
| -------- | -------- | ----- |----- | 
|data|区块交易|TransactionDetails对象|TransactionDetails对象|
|&emsp;&emsp;actualAmount|实际数量|number||
|&emsp;&emsp;amount|数量|number||
|&emsp;&emsp;confirmed|是否确认|string||
|&emsp;&emsp;contract||string||
|&emsp;&emsp;fee|手续费的数量|number||
|&emsp;&emsp;fees|费率|integer(int64)||
|&emsp;&emsp;from|发起地址|string||
|&emsp;&emsp;height|区块高度|integer(int64)||
|&emsp;&emsp;id||integer(int64)||
|&emsp;&emsp;nonce|交易次数|integer(int32)||
|&emsp;&emsp;note|备注|string||
|&emsp;&emsp;pubkey|公钥|string||
|&emsp;&emsp;remarks|备注|string||
|&emsp;&emsp;signature|签名字符串|string||
|&emsp;&emsp;status|状态 0未上块 1待确认 2 已确认|integer(int32)||
|&emsp;&emsp;time|时间|string(date-time)||
|&emsp;&emsp;to|转入地址|string||
|&emsp;&emsp;txhash|交易hash|string||
|&emsp;&emsp;txtype|交易类型(0 发送 1接收)|integer(int32)||
|&emsp;&emsp;type|类型 1:转出 2:转入|integer(int32)||


**响应示例**:
```javascript
{
	"data": {
		"actualAmount": 0,
		"amount": 0,
		"confirmed": "",
		"contract": "",
		"fee": 0,
		"fees": 0,
		"from": "",
		"height": 0,
		"id": 0,
		"nonce": 0,
		"note": "",
		"pubkey": "",
		"remarks": "",
		"signature": "",
		"status": 0,
		"time": "",
		"to": "",
		"txhash": "",
		"txtype": 0,
		"type": 0
	}
}
```


# 钱包接口


## 创建地址


**接口地址**:`/walletAddress/createUwdWallet`


**请求方式**:`POST`


**请求数据类型**:`application/json`


**响应数据类型**:`*/*`


**接口描述**:


**请求参数**:


| 参数名称 | 参数说明 | in    | 是否必须 | 数据类型 | schema |
| -------- | -------- | ----- | -------- | -------- | ------ |
|password|需要创建地址的密码|query|true|string||


**响应状态**:


| 状态码 | 说明 | schema |
| -------- | -------- | ----- | 
|200|OK|CreateUwdWalletResponse|
|201|Created||
|401|Unauthorized||
|403|Forbidden||
|404|Not Found||


**响应参数**:


| 参数名称 | 参数说明 | 类型 | schema |
| -------- | -------- | ----- |----- | 
|data|创建地址返回结果|创建地址返回参数|创建地址返回参数|
|&emsp;&emsp;address|地址|string||
|&emsp;&emsp;mnemonic|助记词|string||
|&emsp;&emsp;password|密码|string||
|&emsp;&emsp;privateKey|私钥|string||


**响应示例**:
```javascript
{
	"data": {
		"address": "",
		"mnemonic": "",
		"password": "",
		"privateKey": ""
	}
}
```


## 获取余额


**接口地址**:`/walletAddress/getBalance`


**请求方式**:`POST`


**请求数据类型**:`application/json`


**响应数据类型**:`*/*`


**接口描述**:


**请求示例**:


```javascript
{
	"name": ""
}
```


**请求参数**:


| 参数名称 | 参数说明 | in    | 是否必须 | 数据类型 | schema |
| -------- | -------- | ----- | -------- | -------- | ------ |
|addressDto|AddressVo|body|true|AddressVo|AddressVo|
|&emsp;&emsp;name|钱包名称||false|string||


**响应状态**:


| 状态码 | 说明 | schema |
| -------- | -------- | ----- | 
|200|OK|响应信息主体«BalanceVo»|
|201|Created||
|401|Unauthorized||
|403|Forbidden||
|404|Not Found||


**响应参数**:


| 参数名称 | 参数说明 | 类型 | schema |
| -------- | -------- | ----- |----- | 
|code|返回标记：成功标记=200，失败标记=500|integer(int32)|integer(int32)|
|data|数据|BalanceVo|BalanceVo|
|&emsp;&emsp;balance||string||
|&emsp;&emsp;nonce||integer(int32)||
|msg|返回信息|string||


**响应示例**:
```javascript
{
	"code": 0,
	"data": {
		"balance": "",
		"nonce": 0
	},
	"msg": ""
}
```


## 获取代币余额


**接口地址**:`/walletAddress/getTokenBalance`


**请求方式**:`POST`


**请求数据类型**:`application/json`


**响应数据类型**:`*/*`


**接口描述**:


**请求示例**:


```javascript
{
	"address": "",
	"contractAddress": ""
}
```


**请求参数**:


**请求参数**:


| 参数名称 | 参数说明 | in    | 是否必须 | 数据类型 | schema |
| -------- | -------- | ----- | -------- | -------- | ------ |
|tokenAddressDto|tokenAddressDto|body|true|代币余额查询|代币余额查询|
|&emsp;&emsp;address|地址||true|string||
|&emsp;&emsp;contractAddress|合约地址||true|string||


**响应状态**:


| 状态码 | 说明 | schema |
| -------- | -------- | ----- | 
|200|OK|响应信息主体«BalanceVo»|
|201|Created||
|401|Unauthorized||
|403|Forbidden||
|404|Not Found||


**响应参数**:


| 参数名称 | 参数说明 | 类型 | schema |
| -------- | -------- | ----- |----- | 
|code|返回标记：成功标记=200，失败标记=500|integer(int32)|integer(int32)|
|data|数据|BalanceVo|BalanceVo|
|&emsp;&emsp;balance||string||
|&emsp;&emsp;nonce||integer(int32)||
|msg|返回信息|string||


**响应示例**:
```javascript
{
	"code": 0,
	"data": {
		"balance": "",
		"nonce": 0
	},
	"msg": ""
}
```