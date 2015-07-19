#用户登录
## api/mobile/index.php?mobile=no&version=1&module=login&loginsubmit=yes

###Request 请求参数（Method：POST）
```python
username  string 用户名
password  string 密码
questionid int 安全问题ID
answer string 安全问题答案
```
###Response【登录成功】
```json
{
    "Version": "1",
    "Charset": "GBK",
    "Variables": {
        "cookiepre": "Dfw4_2132_",
        "auth": "aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa", //未登录时为null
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
    "Message": {         //登录后才有返回
        "messageval": "login_succeed",
        "messagestr": "欢迎您回来，管理员 admin，现在将转入登录前页面"
    }
}
```

###Response【登录失败】
```json
{
    "Version": "1",
    "Charset": "GBK",
    "Variables": {
        "cookiepre": "ood9_2132_",
        "auth": null,
        "saltkey": "U5yrzT24",
        "member_uid": "0",
        "member_username": "",
        "member_avatar": "http://localhost/dz32/uc_server/avatar.php?uid=0&size=small",
        "groupid": "7",
        "formhash": "05ea238b",
        "ismoderator": null,
        "readaccess": "1",
        "notice": {
            "newpush": "0",
            "newpm": "0",
            "newprompt": "0",
            "newmypost": "0"
        }
    },
    "Message": {
        "messageval": "login_invalid",    //登录失败
        "messagestr": "登录失败，您还可以尝试 4 次"    //登录失败提示
    }
}
```

###Response【错误次数过多】
```json
{
    "Version": "1",
    "Charset": "GBK",
    "Variables": {
        "cookiepre": "ood9_2132_",
        "auth": null,
        "saltkey": "U5yrzT24",
        "member_uid": "0",
        "member_username": "",
        "member_avatar": "http://localhost/dz32/uc_server/avatar.php?uid=0&size=small",
        "groupid": "7",
        "formhash": "05ea238b",
        "ismoderator": null,
        "readaccess": "1",
        "notice": {
            "newpush": "0",
            "newpm": "0",
            "newprompt": "0",
            "newmypost": "0"
        }
    },
    "Message": {
        "messageval": "login_strike",
        "messagestr": "密码错误次数过多，请 15 分钟后重新登录"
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