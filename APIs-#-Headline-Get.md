## Request

### Url

```
GET https:/api.sxhengrun.cn/purchase/headline
```

## Response
```json
{
    "active": false,
}
```

或

```json
{
    "id": "3",
    "title": "樱桃",
    "details": "采购烟台大樱桃400斤",
    "publishAt": 1579013155184,
    "publishBy": "123",
    "active": true,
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
}
```

|属性名|参数类型|说明|
|---|---|---|
|id|number|项目ID|
|title|string|标题|
|details|string|详情|
|publishAt|timestamp|发布时间|
|publishBy|string|发布人ID|
|photos.imageId|string|相册图片ID|
|photos.showOrder|int|相册图片顺序(实际上可不管此字段, 返回的数组已经排好序了)|
|photos.url|string|相册图片原图地址|
|photos.thumbUrl|string|相册图片缩略图地址|
