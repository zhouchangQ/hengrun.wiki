## Request

### Url

```
GET https:/api.sxhengrun.cn/purchase/purchase?offset=0&limit=10[&types=type0,type1,...&order=ASC|DESC]
```

### Params

|参数名|参数类型|说明|必填项|默认值|
|---|---|---|---|---|
|offset|long|结果集偏移量|是|无|
|limit|int|结果集大小|是|无|
|types|string[]|采购类型, 多个项目用```,```分隔, 不填表示查询所有类型|否|无|
|order|enum|结果集的排序方式, 按发布时间排序, 可选```ASC```或```DESC```|否|DESC|

## Response

```json
[
    {
        "id": "4",
        "title": "樱桃",
        "tel": "123456",
        "type": "水果",
        "details": "采购烟台大樱桃400斤",
        "publishAt": 1578837018176,
        "publishBy": "xxxx-xxxx-xxxx-xxxx-xxx",
        "completed": false,
        "quoteCount": 1,
        "photos": [
            {
                "userId": "xxxx-xxxx-xxxx-xxxx-xxx",
                "imageId": "xxxx-xxxx-xxxx-xxxx-xxx",
                "showOrder": 0,
                "url": "https://image.sxhengrun.cn/archived/xxxxxxx",
                "thumbUrl": "https://image.sxhengrun.cn/archived/xxxxxx"
            },
            {
                "userId": "xxxx-xxxx-xxxx-xxxx-xxx",
                "imageId": "xxxx-xxxx-xxxx-xxxx-xxx",
                "showOrder": 1,
                "url": "https://image.sxhengrun.cn/archived/xxxxxxx",
                "thumbUrl": "https://image.sxhengrun.cn/archived/xxxxxx"
            }
        ]
    },
    {
        "id": "3",
        "title": "樱桃",
        "tel": "123456",
        "type": "水果",
        "details": "采购烟台大樱桃400斤",
        "publishAt": 1578837012011,
        "publishBy": "xxxx-xxxx-xxxx-xxxx-xxx",
        "completed": false,
        "quoteCount": 10,
        "photos": [
            {
                "userId": "xxxx-xxxx-xxxx-xxxx-xxx",
                "imageId": "xxxx-xxxx-xxxx-xxxx-xxx",
                "showOrder": 0,
                "url": "https://image.sxhengrun.cn/archived/xxxxxxx",
                "thumbUrl": "https://image.sxhengrun.cn/archived/xxxxxx"
            },
            {
                "userId": "xxxx-xxxx-xxxx-xxxx-xxx",
                "imageId": "xxxx-xxxx-xxxx-xxxx-xxx",
                "showOrder": 1,
                "url": "https://image.sxhengrun.cn/archived/xxxxxxx",
                "thumbUrl": "https://image.sxhengrun.cn/archived/xxxxxx"
            }
        ]
    },
    {
        "id": "1",
        "title": "大米",
        "tel": "123456",
        "type": "粮食",
        "details": "采购优质东北大米5吨",
        "publishAt": 1578835174085,
        "publishBy": "xxxx-xxxx-xxxx-xxxx-xxx",
        "completed": false,
        "quoteCount": 1,
        "photos": [
            {
                "userId": "xxxx-xxxx-xxxx-xxxx-xxx",
                "imageId": "xxxx-xxxx-xxxx-xxxx-xxx",
                "showOrder": 0,
                "url": "https://image.sxhengrun.cn/archived/xxxxxxx",
                "thumbUrl": "https://image.sxhengrun.cn/archived/xxxxxx"
            }
        ]
    }
]
```

|属性名|参数类型|说明|
|---|---|---|
|id|number|采购项目ID|
|title|string|采购项目标题|
|tel|number|采购方联系方式|
|type|enum|采购类型|
|details|string|采购详情|
|publishAt|timestamp|采购信息发布时间|
|publishBy|string|采购信息发布人ID|
|completed|boolean|是否已完成采购|
|quoteCount|number|报价数量|
|photos.imageId|string|相册图片ID|
|photos.showOrder|int|相册图片顺序(实际上可不管此字段, 返回的数组已经排好序了)|
|photos.url|string|相册图片原图地址|
|photos.thumbUrl|string|相册图片缩略图地址|
