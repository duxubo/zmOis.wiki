# 哲盟OIS API说明



## 修订历史
| 版本号 | 修订时间   | 修订人 | 修订内容                                            |
| ------ | ---------- | ------ | --------------------------------------------------- |
| 1.0    | 2020-08-13 | 杜旭波 | 创建                                                |
| 1.1    | 2020-12-17 | 杜旭波 | 增加测试对接说明                                    |
| 1.2    | 2020-07-05 | 杜旭波 | 增加税号列表处理栏位                                |
| 1.3    | 2020-07-05 | 杜旭波 | 增加运单轨迹 对外转单 客户账单明细 报价对外查询接口 |
| 1.4    | 2021-09-16 | 杜旭波 | 增加get请求时，需要把？后的参数参与签名计算否则报非法请求|
| 1.5    | 2021-10-16 | 杜旭波 | 增加单件信息相关节点|
| 1.6   | 2021-10-25| 杜旭波 |签名计算参考demo文档url|
| 1.7   | 2021-10-25| 杜旭波 |调用url 参考文档中的{{projectUrl }} 不要直接使用demo 代码中的 |
| 1.8   | 2021-12-23| 杜旭波 |增加单件信息查询接口以及更新tms接口栏位说明|
| 1.9   | 2021-12-31| 杜旭波 |统一说明重量单位KG  尺寸单位CM|






##  1对接说明

请求projectUrl ：

>  http://ois.intelink.net:8003/ois-web/
>
>  账号：XXXXXX
>
>  密码：XXXXXX
>
>
>  #### 注意： 表单方式请求





##  2.签名计算规则  
##  [参考demo URL] https://gitee.com/adxb/zmPrint
### 2.1. 获取token  

> 2.1.1.调用服务接口 （{{projectUrl}}ois/order/getAuth），传入分配好的appKey和appSecret,验证通过后返回access token

### 2.2. 计算签名

> 2.2.1. 拼接所有参数（表单参数和http header原始值） ，将所有参数自然排序，然后做拼接（参数无值的无需拼接）。如： a=1&b=2&c=3&d=4
>
> 2.2.2. 将已经拼接好的参数字符串Base64. 如：Base64(str)
>
> 2.2.3. 将Base64后的字符串+appSecret做MD5。 如：MD5（Base64(str)+appSecret）
>
> 2.2.4. 将MD5后的字符串转换成大写

### 2.3. token解析

> 2.3.1. http header 中存在三个参数 token，sign，version；token 并非真正的token，只是在原始token基础之上做了层伪装。
>
> 2.3.2.  token组成： 
> {"timestamp":1584953245407,"nonce":"slnkda","token":"b535e97f-2293-4b8c-8bdd-b2e9fa96aa77"}
> timestamp 为当前时间戳;   nonce 可以固定slnkda;  token取2.1返回
>
> 2.3.3. 将组装token进行Base64. 如：Base64(token)
>
> 2.3.4. 将 "a"->"-","c"->"#","x"->"^","M"->"$"字符替换

### 2.4. http header 组成

> http header 组成  (获取token以外的接口需要添加以下头信息)
>
> 2.4.1. token 伪装后的值
>
> 2.4.2. sign 签名
>
> 2.4.3. version 客户端版本

### 2.5. 签名生成代码
> 特别注意使用get请求时，?后的参数也要参数签名计算，否则会导致非法请求

### 2.6测试对接要求

> 2.6.1 测试单号要求 Test开头
>



## 3验证授权，



### 请求地址

> 请求地址： {{projectUrl}}ois/order/getAuth

> 切记当前接口的返回值要解析token处理【demo 中的接口和此接口返回结果不一致】

> 一定要查看修订历史

> 请求方式：GET

### 请求参数

| 字段名    | 类型   | 长度 | 校验 | 说明 |
| --------- | ------ | ---- | ---- | ---- |
| appKey    | string |      | 必填 | 账号 |
| appSecret | string |      | 必填 | 密码 |

### 响应参数

| 字段名 | 类型   | 长度 | 校验 | 说明         |
| ------ | ------ | ---- | ---- | ------------ |
| ack    | string |      |      | 验证结果     |
| coid   | string |      |      | 物流公司编码 |
| clno   | string |      |      | 客户编码     |
| token  | string |      |      | token        |

### 接口示例
请求示例demo	

	{{projectUrl}}ois/order/getAuth?appKey=TEST01_00208&appSecret=9935d7f10280485580240638f98132f1



成功响应demo   哲盟提供的代码demo 中的getToken 方法使用该接口返回的token 需要解析token

> 								{
> 									"body": {
> 										"ack": "true",
> 										"clno": "TEST0916",
> 										"coid": "TESTCN",
> 										“token”:“9935d7f101230485580240638f98132f1”
> 									},
> 									"message": "请求成功",
> 									"result_code": 0
> 								}


失败响应demo

```json
 	{
			"body": {
				"ack": "false",
				"coid": ""
				"clno": "",			
			},
			"message": "请求成功",
			"result_code": 0
		}
```







## 4获取渠道列表
### 请求地址

> 请求地址：{{projectUrl}}ois/order/getProductList
>
> 请求方式：POST

### 请求参数

| 字段名 | 类型   | 长度 | 校验 | 说明 |
| ------ | ------ | ---- | ---- | ---- |
| coid   | string |      |      |      |

### 响应参数

| 字段名  | 类型   | 长度 | 校验 | 说明 |
| ------- | ------ | ---- | ---- | ---- |
| hubInId | string |      |      |      |
| name    | string |      |      |      |
| hubType | string |      |      |      |

### 请求示例
请求demo

> {{projectUrl}}ois/order/getProductList
coid=TESTCN



成功响应demo

```json
{
			"body": [
				{
				    "hubInId": 1001,
					"name": "荷兰小包",
					"hubType": "小包"
				},
				{
					"hubInId": 1002,
					"name": "深圳E邮宝"
					"hubType": "小包"
				},
						],
			"message": "请求成功",
			"result_code": 0
		}
```



失败响应demo
	

```json
		{
			"body": [],
			"message": "请求成功",
			"result_code": 0
		}
```





## 5获取label类型列表

### 请求地址

> 请求地址：{{projectUrl}}ois/order/getLabelType
>
> 请求方式：GET

### 请求参数

| 字段名 | 类型   | 长度 | 校验 | 说明         |
| ------ | ------ | ---- | ---- | ------------ |
| coid   | string |      |      | 物流公司编号 |

### 响应参数

| 字段名 | 类型   | 长度 | 校验 | 说明                   |
| ------ | ------ | ---- | ---- | ---------------------- |
| id     | string |      |      |                        |
| name   | string |      |      | Lable                  |
| tplUrl | string |      |      | 文件下载地址           |
| type   | string |      |      | Lable类型（A4，Lable） |



### 接口示例

请求demo	

> {{projectUrl}}ois/order/getLabelType?coid=TESTCN



成功响应demo
		

```json
{
    "body": [
        {
            "id": "",
            "name": "一键打印LABEL",
            "tplUrl": "",
            "type": "LABEL"
        },
        {
            "id": "",
            "name": "一键打印A4",
            "tplUrl": "",
            "type": "A4"
        }
    ],
    "message": "请求成功",
    "result_code": 0
}
```


失败响应demo
		

```json
{
    "body": [],
    "message": "请求成功",
    "result_code": 0
}
```

## 6创建订单

### 请求地址

>请求地址：{{projectUrl}}ois/order/createOrder
>
>请求方式：POST



### 请求参数

| 字段名                      | 类型 | 长度       | 校验 | 说明                                                         |
| --------------------------- | ---- | ---------- | ---- | ------------------------------------------------------------ |
| platformType                | 必填 | string     | 10   | 平台类型  默认（ZYXT）                                                   |
| referenceno                 | 必填 | string     | 40   | 订单号码（必填）                                             |
| refno                       |      | string     | 40   | 转单号码                                                     |
| hubInCode                   | 必填 | string     | 20   | 指定路线                                                     |
| pcs                         |      | Integer    | 11   | 件数（为空时，默认为1）                                      |
| weig                        | 必填 | BigDecimal | 10,3 | 重量（必须>0并且<=999999）                                   |
| goodsType                   |      | string     | 100  | 货物类型（为空时，默认为"普货"）                             |
| codcharge                   |      | BigDecimal | 10,2 | 代收款                                                       |
| codChargeCur                |      | string     | 10   | 代收币别（代收款>0时，必填）                                 |
| remark                      |      | string     | 200  | 备注                                                         |
| reName                      | 必填 | string     | 100  | 收件人（必填）                                               |
| reCompany                   |      | string     | 90   | 收件公司                                                     |
| reTel                       | 必填 | string     | 40   | 收件电话（必填）                                             |
| retel2                      |      | string     | 40   | 收件手机                                                     |
| reAddr                      | 必填 | string     | 500  | 收件地址（必填）                                             |
| reAddr2                     |      | string     | 60   | 收件地址2                                                    |
| reAddr3                     |      | string     | 60   | 收件地址3                                                    |
| reCountryCode               | 必填 | string     | 20   | 收件国家二字码（必填）                                       |
| reCountry                   |      | string     | 60   | 收件国家                                                     |
| reState                     |      | string     | 80   | 收件州/省                                                    |
| reCity                      |      | string     | 80   | 收件城市                                                     |
| reDistrict                  |      | string     | 50   | 收件区县                                                     |
| reHouseNo                   |      | string     | 50   | 收件门牌号                                                   |
| reZip                       |      | string     | 10   | 收件邮编                                                     |
| reEmail                     |      | string     | 100  | 收件邮箱                                                     |
| reCode                      |      | string     | 50   | 收件税号                                                     |
| decValueCur                 | 必填 | string     | 10   | 申报币别                                                     |
| oisInvoices. descrName      |      | string     | 200  | 中文品名                                                     |
| oisInvoices. eDescrNamee    | 有invoice数据时必填 | string     | 200  | 英文品名                                                     |
| oisInvoices.qty             | 有invoice数据时必填 | Integer    | 11   | 申报数量                                                     |
| oisInvoices.price           | 有invoice数据时必填 | BigDecimal | 10,3 | 申报单价                                                     |
| oisInvoices.unit            |      | string     | 100  | 单位                                                         |
| oisInvoices.hsCode          |      | string     | 100  | 海关编码                                                     |
| oisInvoices.origin          |      | string     | 100  | 原产地                                                       |
| oisInvoices.uses            |      | string     | 100  | 用途                                                         |
| oisInvoices.material        |      | string     | 100  | 材质                                                         |
| oisInvoices.brand           |      | string     | 100  | 品牌                                                         |
| oisInvoices.sku             |      | string     | 100  | SKU                                                          |
| oisInvoices.transactionUrl  |      | string     | 500  | 商品链接地址                                                 |
| oisInvoices.remark          |      | string     | 500  | 配货信息                                                     |
| oisInvoices.nWeig           |      | BigDecimal | 10,3 | 毛重（单项品名）                                             |
| oisInvoices.unitWeig        |      | BigDecimal | 10,3 | 单重量（单个数量）                                           |
| oisInvoices.include         |      | string     | 100  | 货物包含                                                     |
| oisInvoices.pcs             |      | Integer    | 11   | 包装件数                                                     |
| pieces.actual             |  有单件数据时必填    | BigDecimal | 10,3   |    单件信息.实重                                                |
| pieces.length             |  有单件数据时必填    | BigDecimal | 10,3   |    单件信息.长                                              |
| pieces.width             |  有单件数据时必填    | BigDecimal | 10,3   |     单件信息.宽                                               |
| pieces.height             |  有单件数据时必填    | BigDecimal | 10,3   |    单件信息.高                                               |
| pieces.remark             |      | string| 200   |     单件信息.备注                                               |
| sdName                      |      | string     | 100  | 寄件人                                                       |
| sdCompany                   |      | string     | 90   | 寄件公司                                                     |
| sdTel                       |      | string     | 40   | 寄件电话                                                     |
| sdAddr                      |      | string     | 120  | 寄件地址                                                     |
| sdCountry                   |      | string     | 60   | 寄件国家                                                     |
| sdState                     |      | string     | 80   | 寄件州/省                                                    |
| sdCity                      |      | string     | 80   | 寄件城市                                                     |
| sdZip                       |      | string     | 10   | 寄件邮编                                                     |
| sdEmail                     |      | string     | 100  | 寄件邮箱                                                     |
| buyerId                     |      | string     | 100  | 买家ID                                                       |
| sellerNick                  |      | string     | 50   | 卖家昵称                                                     |
| isReturnsign                |      | string     | 10   | 是否退回（退回标志，默认N表示不退回，Y标表示退回）           |
| labelUrl                    |      | string     | 300  | LABEL地址                                                    |
| insurance                   |      | BigDecimal | 10,2 | 保险金额                                                     |
| insuranceCur                |      | string     | 10   | 保险币别                                                     |
| ccPayment                   |      | string     | 10   | 付款方式（为空时，默认为"PP";  选项值： PP_寄付，CC_到付， TP_第三方付） |
| ccCharge                    |      | BigDecimal | 10,2 | 到付款                                                       |
| ccChargeCur                 |      | string     | 10   | 到付币别                                                     |
| extra1                      |      | string     | 100  | 扩展字段1                                                    |
| extra2                      |      | string     | 100  | 扩展字段2                                                    |
| extra3                      |      | string     | 100  | 扩展字段3                                                    |
| extra4                      |      | string     | 200  | 扩展字段4                                                    |
| extra5                      |      | string     | 200  | 扩展字段5                                                    |
| taxNoList.owner             | 有税号数据时必填 | string     | 5    | 寄件sd/收件re                                                |
| taxNoList.no                | 有税号数据时必填 | string     | 30   | 税号                                                         |
| taxNoList.type              | 有税号数据时必填 | string     | 30   | 税号类型EOR/VAT/SDT/IOSS ....                                |
| taxNoList.issuerCountryCode |      | string     | 30   | 发行国家简码                                                 |



### 响应参数

| 字段名      | 类型   | 长度 | 校验                | 说明 |
| ----------- | ------ | ---- | ------------------- | ---- |
| referenceno | String |      | 订单号码            |      |
| refno       | String |      | 转单号码            |      |
| labelUrl    | String |      | Lable PDF打印地址   |  创建订单接口返回的label,具有场景局限，要求使用【获取订单Lable】接口获取    |
| invoiceUrl  | String |      | Invoice PDF打印地址 |  创建订单接口返回的label,具有场景局限，要求使用【获取订单Lable】接口获取    |
| orderId     | String |      | 订单id              |      |
| oddNo     | String |      | 运单号码             |      |

### 接口示例（注意：oisInvoices 为数组,taxNoList和reCode 两者只能选择一个，推荐使用taxNoList，reCode 只做兼容）

> body1 ={
> "platformType":"ZYXT",
> "referenceno":"8117473792353062104",
> "refno":"",
> "hubInCode":"4031",
> "pcs":1,
> "weig":32,
> "remark":"11111",
> "reName":"Gorgie",
> "reTel":"1305588581",
> "reTel2":"",
> "reAddr":"서울시중구퇴계로73길16 11층",
> "reAddr2":"11F,16, Toegye-ro 73-gil",
> "reCountryCode":"KR",
> "reState":"Gyeonggi-do",
> "reCity":"Goyang",
> "reZip":"43121",
> "reCode":"",
> "decValueCur":"USD",
> "oisInvoices":[
>   {
>       "descrName":"T恤",
>       "eDescrNamee":"T-Shirts",
>       "qty":1,
>       "price":100,
>       "hsCode":"123123",
>       "sku":"001NewbornCode---01",
>       "remark":"我是买家备注，请查看这：请包装安全再发货，谢谢"
>   }
> ],
> "pieces": [{
> "actual": 12,
> "length": 99,
> "width": 99,
> "height": 4,
> "remark":"备注"
> }],
> "sdName":"QQZS",
> "sdTel":"42353546465467",
> "sdAddr":"XXX街道",
> "sdCountry":"CN",
> "sdState":"广东",
> "sdCity":"深圳",
> "sdZip":"46465",
> "isReturnsign":"N",
> "ccPayment":"PP",
> "codCharge":0,
> "codChargeCur":"USD",
>
> "taxNoList": [
>      {
>          "no": "001",
>          "owner": "re",
>          "source": "print",
>          "type": "DAN"
>      },
>      {
>          "no": "001",
>          "owner": "sd",
>          "source": "print",
>          "type": "SDT"
>      }
>  ]
>
> }

成功响应栏位

>      referenceno		订单号码
>      			refno			转单号码
>      			labelUrl		    Lable PDF打印地址 
>      			invoiceUrl		Invoice PDF打印地址
>      			orderId			订单id 


失败响应demo

> {
> 			"body": "平台类型<null>必填",
> 			"message": "系统错误 [1597287682312McdHLZUl]",
> 			"result_code": 1
> 		}	





## 7.获取订单Lable

### 请求地址

> 请求地址：{{projectUrl}}ois/order/getLabel
>
> 请求方式：GET/POST 推荐

### 请求参数

| 字段名    | 类型   | 长度 | 校验 | 说明                                                         |
| --------- | ------ | ---- | ---- | ------------------------------------------------------------ |
| coid      | string |      |      | 物流公司编号                                                 |
| printType | string |      |      | 打印类型，值可为LABEL、A4                           |
| orderId   | string |      |      | 订单id                                                       |
| Format    | string |      |      | pdf模板地址，用于生成Label的PDF模板URL地址，当Format参数有值时，PrintType参数无需给值 |

### 响应参数

| 字段名   | 类型   | 长度 | 校验 | 说明                           |
| -------- | ------ | ---- | ---- | ------------------------------ |
| ack      | string |      |      | 是否正常生成PDF文件            |
| labelUrl | string |      |      | Label和Invoice的PDF文件URL地址 |

### 接口示例



成功响应demo

```json
str={
"body": {
"ack": "true",
"labelUrl": "http://ip:端口号/label.pdf"
},
"message": "请求成功",
"result_code": 0
}

```



失败响应demo

```json
{
"body": "order_id无效！",
"message": "请求成功",
"result_code": 0
}

```



## 8.运单轨迹追踪

### 请求地址

> 请求地址：{{projectUrl}}/tms/expose/queryTraceoutList
>
> 请求方式：POST

### 请求参数

| 字段名    | 类型   | 长度 | 校验 | 说明                                                         |
| --------- | ------ | ---- | ---- | ------------------------------------------------------------ |
| noList    | string |      | 必填 | 单号集合（多个单号使用回车检分割）多个单号请将回车符转成URL编码，否则无法识别回车符 |
| queryType | string |      | 必填 | 查询类型（1:运单号码、3:参考编号、5:转单号码、99:支持运单号、转单号、参考编号）               |
| companyNo | string |      |  | 公司编码（找物流商IT提供）【已废弃】                                   |

### 响应参数

| 字段名         | 类型   | 长度 | 校验 | 说明         |
| -------------- | ------ | ---- | ---- | ------------ |
| scanDatetime   | Date   |      |      | 扫描时间     |
| scanStation    | string |      |      | 位置         |
| remark         | string |      |      | 轨迹描述     |
| scanCode       | string |      |      | 扫描节点编码 |
| scanName       | string |      |      | 扫描节点名称    |
| createDatetime | Date   |      |      | 上传时间 【已废弃】    |
| ctrStation     | string |      |      | 跟踪记录 【已废弃】     |
| scanStatus     | string |      |      | 跟踪状态  【已废弃】    |
| scanTime       | string |      |      | 时间  【已废弃】        |
| scanUserName   | string |      |      | 操作员 【已废弃】       |



### 接口示例

请求demo

```json
body1={
    "companyNo":"LHYTCN",
    "custNo":"L03532",
    "queryType":"1",
    "noList":"401230701L"
}

```



成功响应demo

```json
{
    "result_code": 0,
    "body": [ {
            "createDatetime": 1625645929000,
            "ctrStation": "",
            "scanName": "系统产生",
            "scanStation": "广州分拨",
            "scanDatetime": 1625645929000,
            "scanTime": "2021/07/07 03:18",
            "scanStatus": "收货",
            "remark": "【广州分拨】已收到快件",
            "scanUserName": "杨贵颖",
            "scanCode": "PU"
        }  ],
    "message": "请求成功"
}

```





## 9.对外转单接口

### 请求地址

> 请求地址：{{projectUrl}}tms/expose/queryRefnoList
>
> 请求方式：POST

### 请求参数

| 字段名    | 类型   | 长度 | 校验 | 说明                                                         |
| --------- | ------ | ---- | ---- | ------------------------------------------------------------ |
| jobnoStr  | string |      | 必填 | 单号集合（多个单号使用回车检分割）多个单号请将回车符转成URL编码，否则无法识别回车符 |
| codeType  | string |      | 必填 | 查询类型（1:运单号码、3:参考编号）                           |
| companyNo | string |      |  | 公司编码（找物流商IT提供）【已废弃】                                   |

### 响应参数

| 字段名      | 类型   | 长度 | 校验 | 说明     |
| ----------- | ------ | ---- | ---- | -------- |
| jobno       | string |      |      | 运单编号 |
| referenceno | string |      |      | 参考编号 |
| refno       | string |      |      | 转单号码 |



### 接口示例

请求demo

```json
body1={
    "companyNo":"LHYTCN",
    "codeType":"1",
    "jobnoStr":"401230701L"
}
```



成功响应demo

```json
{
    "result_code": 0,
    "body": [
        {
            "refno": "8995651313",
            "referenceno": "5385338954",
            "jobno": "401230701L"
        }
    ],
    "message": "请求成功"
}

```





## 10.客户账单明细 

### 请求地址

> 请求地址：{{projectUrl}}tms/expose/queryInvoiceDetailList
>
> 请求方式：POST

### 请求参数

| 字段名    | 类型   | 长度 | 校验 | 说明                           |
| --------- | ------ | ---- | ---- | ------------------------------ |
| companyNo | string |      |  | 租户编码（每个租户的私有编码）【已废弃】 |
| custNo    | string |      |  | 客户编码  【已废弃】   |
| startDate | Date   |      | 必填 | 起始时间                       |
| endDate   | Date   |      | 必填 | 终止时间                       |

### 响应参数

| 字段名      | 类型       | 长度 | 校验 | 说明     |
| ----------- | ---------- | ---- | ---- | -------- |
| jobno       | string     |      |      | 运单编号 |
| referenceno | string     |      |      | 参考编号 |
| ardedName   | string     |      |      | 科目名称 |
| formula     | string     |      |      | 计算公式 |
| charge      | BigDecimal |      |      | 金额     |
| chargeCur   | string     |      |      | 币别     |
| sdDate      | Date       |      |      | 寄件日期 |
| remark      | string     |      |      | 账单备注 |



### 接口示例

请求demo

```json
 body1={  "companyNo":"LHYTCN",
    "custNo":"L01329",
    "startDate":"1626710400000",
    "endDate":"1626948358735"
}
```



成功响应demo

```json
{
    "result_code": 0,
    "body": [
        {
            "sdDate": 1626751223000,
            "charge": 822.96,
            "referenceno": "401243154L",
            "jobno": "401243154L",
            "formula": "(698.9)*1.1775",
            "remark": "",
            "chargeCur": "CNY",
            "ardedName": "应收运费"
        },
        {
            "sdDate": 1626751223000,
            "charge": 161.50,
            "referenceno": "401243154L",
            "jobno": "401243154L",
            "formula": "19*8.5",
            "remark": "",
            "chargeCur": "CNY",
            "ardedName": "应收HKDHL旺季附加费"
        },
        {
            "sdDate": 1626929222000,
            "charge": 26.00,
            "referenceno": "D4215064",
            "jobno": "401246163L",
            "formula": "",
            "remark": "顺丰到付运费26元",
            "chargeCur": "CNY",
            "ardedName": "应收到付手续费"
        }
    ],
    "message": "请求成功"
}

```





## 11.报价对外查询

### 请求地址

> 请求地址：{{projectUrl}}tms/expose/queryQuoteList
>
> 请求方式：POST

### 请求参数

| 字段名    | 类型       | 长度 | 校验 | 说明                       |
| --------- | ---------- | ---- | ---- | -------------------------- |
| custNo    | string     |      |  | 客户编码  【已废弃】                 |
| statTime  | Date       |      | 必填 | 报价时间                   |
| companyNo | string     |      |  | 公司编码（找物流商IT提供）【已废弃】 |
| destNo    | string     |      | 必填 | 目的地编码                 |
| weig      | BigDecimal |      | 必填 | 收费重                     |
| packing   | string     |      | 必填 | 包装类型编码               |
| reZip     | string     |      |      | 收件邮编                   |

### 响应参数

| 字段名              | 类型       | 长度 | 校验 | 说明         |
| ------------------- | ---------- | ---- | ---- | ------------ |
| code                | string     |      |      | 指定路线编码 |
| name                | string     |      |      | 指定路线名称 |
| weig                | BigDecimal |      |      | 收费重       |
| standardFeeSum      | BigDecimal |      |      | 总费用CNY    |
| otherFeeUnitSum     | BigDecimal |      |      | 单价CNY      |
| standardCharge      | BigDecimal |      |      | 运费CNY      |
| quoteFee            | BigDecimal |      |      | 原币运费     |
| otherStandardFeeSum | BigDecimal |      |      | 附加费CNY    |
| currency            | string     |      |      | 币别         |
| formulaView         | string     |      |      | 费用计算公式 |



### 接口示例

请求demo

```json
body1={
    "companyNo":"LHYTCN",
    "custNo":"L01329",
    "destNo":"AD",
    "packing":"WPX",
    "reZip":"100001",
    "statNo":"ZB",
    "statTime":1626925089646,
    "weig":1
}
```



成功响应demo

```json
{
    "result_code": 0,
    "body": [{
            "divSize": 0.0,
            "code": "DHL到付",
            "quoteFee": 90.000,
            "standardCharge": 90.000,
            "name": "DHL到付",
            "standardFeeSum": 90.00,
            "currency": "CNY",
            "otherFeeUnitSum": 90.00,
            "weig": 1,
            "otherStandardFeeSum": 0.00,
            "formulaView": "90"
        } ],
    "message": "请求成功"
}

```

## 12.单件信息查询
请求地址

> 请求地址：{{projectUrl}}tms/expose/queryPcsData
>

请求方式`post`

请求参数

| 字段名    | 类型 |  长度    | 必填 | 单号                               |
| -------- | ------ | ---- | ---- | ---------------------------------- |
| jobno    | string |      | 必填 | 单号                               |
| codeType | string |      | 必填 | 查询类型（1:运单号码、3:参考编号） |




响应参数

| 字段名 | 类型   | 长度 | 校验 | 说明       |
| ------ | ------ | ---- | ---- | ---------- |
| length | Double |      |      | 长（cm）   |
| width  | Double |      |      | 宽（cm）   |
| height | Double |      |      | 高（cm）   |
| actual | Double |      |      | 实重（kg） |


请求demo

```json
body1={
    "jobno":"test123",
    "custNo":"1"
}
```


成功响应demo

```json
{
    "body": [
        {
            "actual": 10,
            "height": 10,
            "length": 10,
            "width": 10
        }
    ],
    "message": "请求成功",
    "result_code": 0,
    "traceId": "1640154701712MePHwxDG"
}
```




## 其他注意事项

> 1签名相关code
>
>    INVALID_TOKEN(432, "无效TOKEN"),
>
>    APP_AUTH_ERROR(1001, "AppKey或AppSecret错误,请检查！"),
>
>    INVALID_TOKEN1(1002, "无效的 Access Token！"),
>
>    ILLEGAL_REQ(1003, "非法请求！"),
>
>    EXPIRED_REQ(1004, "请求已过期！"),
>
>    SIGN_ERROR(1005, "非法请求！");
>
>    2 当code= 1004或1005 就需要获取一次token	
>
>    3 hubInCode 优先取值渠道列表中的hubInId	