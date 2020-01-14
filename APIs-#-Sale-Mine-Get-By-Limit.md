## Request

### Url

```
GET https:/api.sxhengrun.cn/purchase/sale/mine?offset=0&limit=10[&types=type0,type1,...&order=ASC|DESC]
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
        "id": "2",
        "title": "快来买",
        "tel": "123456",
        "type": "蔬菜",
        "details": "我这货多给钱就卖",
        "publishAt": 1579011961154,
        "publishBy": "1",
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
        "title": "快来买",
        "tel": "123456",
        "type": "蔬菜",
        "details": "我这货多给钱就卖",
        "publishAt": 1579011961154,
        "publishBy": "1",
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
        "title": "快来买",
        "tel": "123456",
        "type": "蔬菜",
        "details": "我这货多给钱就卖",
        "publishAt": 1579011961154,
        "publishBy": "1",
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
|id|number|项目ID|
|title|string|标题|
|tel|number|联系方式|
|type|enum|类型|
|details|string|详情|
|publishAt|timestamp|发布时间|
|publishBy|string|发布人ID|
|photos.imageId|string|相册图片ID|
|photos.showOrder|int|相册图片顺序(实际上可不管此字段, 返回的数组已经排好序了)|
|photos.url|string|相册图片原图地址|
|photos.thumbUrl|string|相册图片缩略图地址|
