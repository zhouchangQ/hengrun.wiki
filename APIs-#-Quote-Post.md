## Request

### Url

```
POST https://api.sxhengrun.cn/purchase/quote?purchaseId=14
```

### Body

```application/json```

```json
{
    "title": "樱桃",
    "tel": "1234567",
    "details": "我这货多,给钱就卖",
    "photos": [
        {
            "imageId": "xxxx-xxxx-xxxx-xxxx-xxxx"
        },
        {
            "imageId": "xxxx-xxxx-xxxx-xxxx-xxxx"
        }
    ]
}
```

|属性名|参数类型|说明|
|---|---|---|
|title|string|标题|
|tel|number|联系方式|
|details|string|详情|
|photos|object[]|相册图片, 有序数组|
|photos.imageId|string|相册图片ID|

## Response

空白, 状态码200即表示更新成功
