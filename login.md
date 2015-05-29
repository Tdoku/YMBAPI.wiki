#用户登录
## api/mobile/index.php?mobile=no&version=1&module=login

###Request
```python
username  用户名
password  密码
questionid 安全问题
answer 安全问题答案
```
###Response【登录后】
```json
{
    "Version": "1",
    "Charset": "GBK",
    "Variables": {
        "cookiepre": "Dfw4_2132_",
        "auth": "0ee8l87z34uNJbMCC/R13v9sxk1n7v6/VCe57cilyylJHuKunwYhzf9f/9sfxkFatu7RRI2oBhNjipJxvVVE",
        "saltkey": "Pe8GwXHH",
        "member_uid": "1",
        "member_username": "admin",
        "member_avatar": "http://localhost/discuz/uc_server/avatar.php?uid=1&size=small",
        "groupid": "1",
        "formhash": "c6232c8e",
        "ismoderator": null,
        "readaccess": "200",
        "notice": {
            "newpush": "0",
            "newpm": "0",
            "newprompt": "0",
            "newmypost": "0"
        }
    },
    "Message": {
        "messageval": "login_succeed",
        "messagestr": "欢迎您回来，管理员 admin，现在将转入登录前页面"
    }
}
```

###Response【登录前】
```json
{
    "Version": "1",
    "Charset": "GBK",
    "Variables": {
        "cookiepre": "Dfw4_2132_",
        "auth": null,
        "saltkey": "HstSsGaR",
        "member_uid": "0",
        "member_username": "",
        "member_avatar": "http://localhost/discuz/uc_server/avatar.php?uid=0&size=small",
        "groupid": "7",
        "formhash": "711d66a4",
        "ismoderator": null,
        "readaccess": "1",
        "notice": {
            "newpush": "0",
            "newpm": "0",
            "newprompt": "0",
            "newmypost": "0"
        }
    }
}
```