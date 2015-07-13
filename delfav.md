###删除帖子收藏 api/mobile/index.php?mobile=no&version=1&module=favthread&op=delete&deletesubmit=yes
###删除论坛收藏 api/mobile/index.php?mobile=no&version=1&module=favforum&op=delete&deletesubmit=yes

###Request请求参数（Method：POST）
```php
favid int 收藏id
formhash string formhash
```

###Response
```json
{
    "Version": "1",
    "Charset": "GBK",
    "Variables": {
        "cookiepre": "ood9_2132_",
        "auth": "aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
        "saltkey": "Bpg09NWD",
        "member_uid": "123456",
        "member_username": "ムギ師匠",
        "member_avatar": "http://localhost/dz32/uc_server/avatar.php?uid=1&size=small",
        "groupid": "1",
        "formhash": "e3e35319",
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
        "messageval": "do_success",
        "messagestr": "操作成功 "
    }
}
```