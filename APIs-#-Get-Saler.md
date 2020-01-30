## Request

### Url

```
GET https:/uc.sxhengrun.cn/api/saler?offset=0&limit=10[&scopes=type0,type1]
```

### Params

|参数名|参数类型|说明|必填项|默认值|
|---|---|---|---|---|
|offset|long|结果集偏移量|是|无|
|limit|int|结果集大小|是|无|
|scopes|string[]|采购类型, 多个项目用```,```分隔, 不填表示查询所有类型|否|无|

## Response

```json
[
    {
        "mobile": "1234456777",
        "berth": "2-11-2",
        "fullName": "王老五",
        "scope": "水果",
        "nickName": "xxxx",
        "companyName": "1578837018176"
    },
    {
        "mobile": "1234456777",
        "berth": "2-11-2",
        "fullName": "王老五",
        "scope": "水果",
        "nickName": "xxxx",
        "companyName": "1578837018176"
    },{
        "mobile": "1234456777",
        "berth": "2-11-2",
        "fullName": "王老五",
        "scope": "水果",
        "nickName": "xxxx",
        "companyName": "1578837018176"
    }
]
```

|属性名|参数类型|说明|
|---|---|---|
|mobile|string|手机号|
|berth|string|铺位|
|fullName|string|姓名|
|nickName|string|昵称|
|scope|string|供货类型|
|companyName|string|公司名称|
