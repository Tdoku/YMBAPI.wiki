#用户登录
## api/mobile/index.php?mobile=no&version=1&module=login

###POST
```python
username  用户名
password  密码
questionid 安全问题
answer 安全问题答案
```
###Response【登录成功】
```json
{
    "Version": "1",
    "Charset": "GBK",
    "Variables": {
        "cookiepre": "Dfw4_2132_",
        "auth": "0ee8l87z34uNJbMCC/R13v9sxk1n7v6/VCe57cilyylJHuKunwYhzf9f/9sfxkFatu7RRI2oBhNjipJxvVVE", //登录前为null
        "saltkey": "Pe8GwXHH",
        "member_uid": "1",  //用户uid
        "member_username": "admin",  //用户名
        "member_avatar": "http://localhost/discuz/uc_server/avatar.php?uid=1&size=small",  //用户头像
        "groupid": "1",
        "formhash": "c6232c8e",  //formhash
        "ismoderator": null,
        "readaccess": "200",  //阅读权限
        "notice": {           //用户消息提示
            "newpush": "0",  
            "newpm": "0",
            "newprompt": "0",
            "newmypost": "0"
        }
    },
    "Message": {         //后返回
        "messageval": "login_succeed",
        "messagestr": "欢迎您回来，管理员 admin，现在将转入登录前页面"
    }
}
```

###Response【登录失败】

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