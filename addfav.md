###收藏论坛 api/mobile/index.php?mobile=no&version=1&module=favforum&favoritesubmit=yes
###收藏帖子 api/mobile/index.php?mobile=no&version=1&module=favthread&favoritesubmit=yes

###Request请求参数（Method：POST）
```php
id int 论坛id（必填）
formhash string formhash （必填）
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
        "messageval": "favorite_do_success",
        "messagestr": "信息收藏成功 "
    }
}
```
###Response［错误提示］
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
        "messageval": "favorite_repeat",
        "messagestr": "抱歉，您已收藏，请勿重复收藏"
    }
}
```