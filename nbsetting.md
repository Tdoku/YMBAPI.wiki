@用户必须先写入位置记录后才能更新此页设置，否则result返回结果固定=0

###搜索设置 plugin.php?id=ymb_api&module=set&flag={flag}

###Request请求参数（Method：GET）
```python
flag int 搜索设定值：0=全部, 1=只看汉子, 2=只看妹子
```
###Response
```json
{
    "Version": null,
    "Charset": "GBK",
    "Variables": 
{
    "cookiepre": "EeqY_2132_",
    "auth": "aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
    "saltkey": "Bpg09NWD",
    "member_uid": "123456",
    "member_username": "ムギ師匠",
    "member_avatar": "http://localhost/uc_server/data/avatar/000/13/53/86_avatar_small.jpg",
    "groupid": "1",
    "formhash": "7e98fbc5",
    "ismoderator": null,
    "readaccess": "255",
    "notice": 
        {
            "newpush": "0",
            "newpm": "0",
            "newprompt": "0",
            "newmypost": "0"
        },
        "error_status": "0",  //错误状态：0=无错误
        "result": "0"  //处理结果：1=更新成功，0=未更新成功
    }
}
```

###性别设置 plugin.php?id=ymb_api&module=set&gender={gender}

###Request请求参数（Method：GET）
```python
gender int 性别：1=男, 2=女
```

###Response
```json
{
    "Version": null,
    "Charset": "GBK",
    "Variables": 
{
    "cookiepre": "EeqY_2132_",
    "auth": "aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
    "saltkey": "Bpg09NWD",
    "member_uid": "123456",
    "member_username": "ムギ師匠",
    "member_avatar": "http://localhost/uc_server/data/avatar/000/13/53/86_avatar_small.jpg",
    "groupid": "1",
    "formhash": "7e98fbc5",
    "ismoderator": null,
    "readaccess": "255",
    "notice": 
        {
            "newpush": "0",
            "newpm": "0",
            "newprompt": "0",
            "newmypost": "0"
        },
        "error_status": "0",  //错误状态：0=无错误
        "result": "0"  //处理结果：1=更新成功，0=未更新成功
    }
}
```