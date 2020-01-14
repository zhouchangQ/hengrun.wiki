## Request

### Url

```
POST https://api.sxhengrun.cn/purchase/sale
```

### Body

```application/json```

```json
{
    "id": "12",
    "title": "快来买",
    "tel": "123456",
    "type": "水果",
    "details": "我这货多给钱就卖",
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
|id|number|项目ID, 传ID表示更新, 不传表示新增|
|title|string|标题|
|tel|number|联系方式|
|type|enum|类型|
|details|string|详情|
|photos|object[]|相册图片, 有序数组|
|photos.imageId|string|相册图片ID|

## Response

空白, 状态码200即表示更新成功
