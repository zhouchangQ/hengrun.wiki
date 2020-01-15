## Request

### Url

```
POST https://api.sxhengrun.cn/purchase/headline/edit
```

### Body

```application/json```

```json
{
    "title": "樱桃",
    "details": "采购烟台大樱桃400斤",
    "active": true,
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
|details|string|详情|
|active|boolean|是否开启弹框|
|photos|object[]|相册图片, 有序数组|
|photos.imageId|string|相册图片ID|

## Response

空白, 状态码200即表示更新成功
