## Request

### Url

```
POST https://api.sxhengrun.cn/purchase/sale
```

### Body

```application/json```

```json
{
    "id": "3",
    "title": "大白菜",
    "tel": "88888888",
    "type": "蔬菜",
    "details": "入冬啦，大量白菜出售！",
    "photos": [
        {
            "imageId": "xxxx-xxxx-xxxx-xxxx"
        },
        {
            "imageId": "xxxx-xxxx-xxxx-xxxx"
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
