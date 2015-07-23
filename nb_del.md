#删除位置信息
## index.php
###Request请求参数（Method：POST）
```php
module string lbs（必填）
sousa string del（必填）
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
引用 plugin.php?id=ymb_api&module=del