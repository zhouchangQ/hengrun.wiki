## Request

### Url

```
GET https://uc.sxhengrun.cn/api/purchaser
```

## Response

```json
[
    {
        "userId": "xxxx",
        "fullName": "王老五",
        "mobile": "1xxxxxxx"
    },
    {
        "userId": "xxxxx",
        "fullName": "张老三",
        "mobile": "12345678"
    }
]
```

* fullName可能没有值（null或undefined），注意处理