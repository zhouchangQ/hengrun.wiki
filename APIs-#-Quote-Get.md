## Request

### Url

```
GET https:/api.sxhengrun.cn/purchase/quote?purchaseId=14
```

### Params

|参数名|参数类型|说明|必填项|默认值|
|---|---|---|---|---|
|purchaseId|long|采购ID|是|无|

## Response

```json
[
    {
        "id": "5",
        "tel": "1234567",
        "details": "我这货多,给钱就卖",
        "quoteAt": 1578841208743,
        "quoteBy": "xxxx-xxxx-xxxx-xxxx-xxx",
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
        "id": "6",
        "tel": "1234567",
        "details": "我这货多,给钱就卖",
        "quoteAt": 1578841208743,
        "quoteBy": "xxxx-xxxx-xxxx-xxxx-xxx",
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
        "id": "7",
        "tel": "1234567",
        "details": "我这货多,给钱就卖",
        "quoteAt": 1578841208743,
        "quoteBy": "xxxx-xxxx-xxxx-xxxx-xxx",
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
|tel|number|联系方式|
|details|string|详情|
|quoteAt|timestamp|报价时间|
|quoteBy|string|报价人ID|
|photos.imageId|string|相册图片ID|
|photos.showOrder|int|相册图片顺序(实际上可不管此字段, 返回的数组已经排好序了)|
|photos.url|string|相册图片原图地址|
|photos.thumbUrl|string|相册图片缩略图地址|