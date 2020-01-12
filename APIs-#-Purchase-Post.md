## Request

### Url

```
POST https://api.sxhengrun.cn/purchase/purchase
```

### Body

```application/json```

```json
{
    "id": "12",
    "title": "樱桃",
    "tel": "123456",
    "type": "水果",
    "details": "采购烟台大樱桃400斤",
    "completed": false,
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
|id|number|采购项目ID, 传ID表示更新, 不传表示新增|
|title|string|采购项目标题|
|tel|number|采购方联系方式|
|type|enum|采购类型|
|details|string|采购详情|
|completed|boolean|是否已完成采购|
|photos|object[]|相册图片, 有序数组|
|photos.imageId|string|相册图片ID|

## Response

空白, 状态码200即表示更新成功
