#用户登录 
##index.php

###Request 请求参数（Method：POST）
```php
module string login（必填）

username  string 用户名
password  string 密码
questionid int 安全问题ID (没有可不传）
answer string 安全问题答案 (没有可不传）
```

###Request 安全问题及对应值
```php
0  安全提问(未设置请忽略)
1  母亲的名字
2  爷爷的名字
3  父亲出生的城市
4  您其中一位老师的名字
5  您个人计算机的型号
6  您最喜欢的餐馆名称
7  驾驶执照最后四位数字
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
    "Message": {
        "messageval": "login_invalid",    //登录失败
        "messagestr": "登录失败，您还可以尝试 4 次"    //登录失败提示
    }
```

###Response【错误次数过多】
```json
    "Message": {
        "messageval": "login_strike",
        "messagestr": "密码错误次数过多，请 15 分钟后重新登录"
    }
```

Note:
引用 api/mobile/index.php?mobile=no&version=1&module=login&loginsubmit=yes