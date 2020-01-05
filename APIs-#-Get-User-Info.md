## Request

### Url

```
GET https://uc.sxhengrun.cn/oauth/user_info
```

## Response

```json
{
    "user": {
        "userId": "xxxxxxxx",
        "username": "demo",
        "accountNonExpired": true,
        "accountNonLocked": true,
        "credentialsNonExpired": true,
        "enabled": true
    },
    "authority": [
        "ADMIN",
        "PURCHASER"
    ]
}
```
其中```authority```字段表示用户权限, 具备```ADMIN```为超管, 具备```PURCHASER```为恒润采购员,修改用户权限后, 此接口不会立即生效, 需重新申请或用refresh_token续期```Token```才行