# Token

系统采用OAuth2.0作为身份验证方式, 首先通过获取Token接口获取Token, Token是一个UUID字符串, 如```e25a052c-2ac2-44f1-a4a2-4ffa52f54636```, 访问其他接口时, 在请求头添加```Authorization:bearer e25a052c-2ac2-44f1-a4a2-4ffa52f54636```

# 国际化

在请求头中包含```Accept-Language:zh-cn```即可实现国际化, 可接受的语言代码有```zh-cn```, ```en-us```

# APIs

## User Center

* [获取短信验证码](APIs-%23-Get-SMS-Code)
* [获取Token(登录, 支持一键注册)](APIs-%23-Get-OAuth2-Token)
* [获取用户权限](APIs-%23-Get-User-Info)
* [获取用户信息](APIs-%23-Get-User-Profile)
* [保存用户信息](APIs-%23-Post-User-Profile)
* [获取所有采购员信息](APIs-%23-Get-Purchaser)
* [新增采购员信息](APIs-%23-Post-Purchaser)
* [删除采购员信息](APIs-%23-Delete-Purchaser)
* [分页查询供应商信息](APIs-%23-Get-Saler)

## 图片服务

* [图片上传下载](STAR-APIs-%23-Image)

## 采购

* [获取采购信息](APIs-%23-Purchase-Get-By-Limit)
* [新增/修改采购信息](APIs-%23-Purchase-Post)
* [删除采购信息](APIs-%23-Purchase-Delete)
* [完成采购](APIs-%23-Purchase-Complete)
* [报价](APIs-%23-Quote-Post)
* [查看报价](APIs-%23-Quote-Get)

## 甩卖

* [获取甩卖信息](APIs-%23-Sale-Get-By-Limit)
* [获取我发布的甩卖信息](APIs-%23-Sale-Mine-Get-By-Limit)
* [新增/修改甩卖信息](APIs-%23-Sale-Post)
* [删除甩卖信息](APIs-%23-Sale-Delete)

## 弹框

* [普通用户获取弹框数据](APIs-%23-Headline-Get)
* [管理员获取弹框数据用于编辑](APIs-%23-Headline-Edit-Get)
* [保存弹框数据](APIs-%23-Headline-Edit-Post)

