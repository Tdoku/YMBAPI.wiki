@用户必须先写入位置记录后才能更新此页设置，否则返回结果固定result=0

#1. 更新搜索设置 
## index.php
###Request请求参数（Method：POST）
```php
module string lbs（必填）
sousa string set（必填）

flag int 搜索设定值：0=全部, 1=只看汉子, 2=只看妹子（必填）
```

#2. 更新性别设置
## index.php
###Request请求参数（Method：POST）
```php
module string lbs（必填）
sousa string set（必填）

gender int 性别：1=男, 2=女（必填）
```

###Response
```json
{
    "Version": "1",
    "Charset": "GBK",
    "Variables": {
        "cookiepre": "ood9_2132_",
        "auth": "aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
        "saltkey": "qdkSCFNn",
        "member_uid": "1",
        "member_username": "admin",
        "member_avatar": "http://localhost/dz32/uc_server/avatar.php?uid=1&size=small",
        "groupid": "1",
        "formhash": "f1511567",
        "ismoderator": null,
        "readaccess": "200",
        "notice": {
            "newpush": "0",
            "newpm": "0",
            "newprompt": "0",
            "newmypost": "0"
        },
        "result": "1"   //处理结果：1=更新成功，0=未更新成功
    }
}
```

Note
引用 plugin.php?id=ymb_api&module=set&flag={flag}
引用 plugin.php?id=ymb_api&module=set&gender={gender}