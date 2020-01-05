## Request

### Url

```
POST https://uc.sxhengrun.cn/api/sendSmsCode
```

### Body

```
application/x-www-form-urlencoded or multipart/form-data
```

|参数名|类型|说明|是否必填|默认值|
|---|---|---|---|---|
|mobile|string|接收短信的手机号|是|无|
|bizCode|string|业务代码```SIGN_UP```, ```SIGN_IN```, ```RESET_PASSWORD```|是|无|

## Response

### Body

Empty