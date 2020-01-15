## Request

### Url

```
GET https:/api.sxhengrun.cn/purchase/sale?offset=0&limit=10[&types=type0,type1,...&order=ASC|DESC]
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
        "id": "3",
        "title": "大白菜",
        "tel": "88888888",
        "type": "蔬菜",
        "details": "入冬啦，大量白菜出售！",
        "publishAt": 1579076252873,
        "publishBy": "xxxx-xxxx-xxxx-xxxx-xxxx",
        "photos": [
            {
                "userId": "xxxx-xxxx-xxxx-xxxx-xxxx",
                "imageId": "xxxx-xxxx-xxxx-xxxx-xxxx",
                "showOrder": 0,
                "url": "https://image.sxhengrun.cn/archived/xxxx-xxxx-xxxx-xxxx-xxxx",
                "thumbUrl": "https://image.sxhengrun.cn/archived/xxxx-xxxx-xxxx-xxxx-xxxx"
            },
            {
                "userId": "xxxx-xxxx-xxxx-xxxx-xxxx",
                "imageId": "xxxx-xxxx-xxxx-xxxx-xxxx",
                "showOrder": 1,
                "url": "https://image.sxhengrun.cn/archived/xxxx-xxxx-xxxx-xxxx-xxxx",
                "thumbUrl": "https://image.sxhengrun.cn/archived/xxxx-xxxx-xxxx-xxxx-xxxx"
            }
        ]
    },
    {
        "id": "2",
        "title": "黄瓜",
        "tel": "123456",
        "type": "蔬菜",
        "details": "大量黄瓜，给钱就卖",
        "publishAt": 1579076150301,
        "publishBy": "xxxx-xxxx-xxxx-xxxx-xxxx",
        "photos": [
            {
                "userId": "xxxx-xxxx-xxxx-xxxx-xxxx",
                "imageId": "xxxx-xxxx-xxxx-xxxx-xxxx",
                "showOrder": 0,
                "url": "https://image.sxhengrun.cn/archived/xxxx-xxxx-xxxx-xxxx-xxxx",
                "thumbUrl": "https://image.sxhengrun.cn/archived/xxxx-xxxx-xxxx-xxxx-xxxx"
            },
            {
                "userId": "xxxx-xxxx-xxxx-xxxx-xxxx",
                "imageId": "xxxx-xxxx-xxxx-xxxx-xxxx",
                "showOrder": 1,
                "url": "https://image.sxhengrun.cn/archived/xxxx-xxxx-xxxx-xxxx-xxxx",
                "thumbUrl": "https://image.sxhengrun.cn/archived/xxxx-xxxx-xxxx-xxxx-xxxx"
            }
        ]
    },
    {
        "id": "1",
        "title": "樱桃",
        "tel": "123456",
        "type": "水果",
        "details": "采购烟台大樱桃400斤",
        "publishAt": 1579076048114,
        "publishBy": "xxxx-xxxx-xxxx-xxxx-xxxx",
        "photos": [
            {
                "userId": "xxxx-xxxx-xxxx-xxxx-xxxx",
                "imageId": "xxxx-xxxx-xxxx-xxxx-xxxx",
                "showOrder": 0,
                "url": "https://image.sxhengrun.cn/archived/xxxx-xxxx-xxxx-xxxx-xxxx",
                "thumbUrl": "https://image.sxhengrun.cn/archived/xxxx-xxxx-xxxx-xxxx-xxxx"
            },
            {
                "userId": "xxxx-xxxx-xxxx-xxxx-xxxx",
                "imageId": "xxxx-xxxx-xxxx-xxxx-xxxx",
                "showOrder": 1,
                "url": "https://image.sxhengrun.cn/archived/xxxx-xxxx-xxxx-xxxx-xxxx",
                "thumbUrl": "https://image.sxhengrun.cn/archived/xxxx-xxxx-xxxx-xxxx-xxxx"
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
