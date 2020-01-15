# 上传图片

## Request

### Url

```
POST https://api.sxhengrun.cn/image/image
```

### Content-Type

```multipart/form-data```

|参数名|数据类型|说明|是否必填|默认值|
|---|---|---|---|---|
|image|file|图片文件|是|无|

## Response

```0572cad0-f057-4c20-856c-2eb71eb6679e```

图片ID

# 查询已上传的图片信息

## Request

### Url

```
GET https://api.sxhengrun.cn/image/image/{imageId}
```

|参数名|数据类型|说明|是否必填|默认值|
|---|---|---|---|---|
|imageId|string|图片ID|是|无|

## Response

```json
{
    "id": "xxxx-xxxx-xxxx-xxxx",
    "filename": "IMG_3032.jpg",
    "originWidth": 4032,
    "originHeight": 3024,
    "originFileSize": 2969011,
    "originSavedId": "xxxx-xxxx-xxxx-xxxx",
    "originUrl": "https://image.sxhengrun.cn/archived/xxxx-xxxx-xxxx-xxxx",
    "thumbWidth": 400,
    "thumbHeight": 300,
    "thumbFileSize": 99390,
    "thumbSavedId": "xxxx-xxxx-xxxx-xxxx",
    "thumbUrl": "https://image.sxhengrun.cn/archived/xxxx-xxxx-xxxx-xxxx",
    "uploadedAt": 1578131055312,
    "uploadedBy": "xxxx-xxxx-xxxx-xxxx"
}
```
