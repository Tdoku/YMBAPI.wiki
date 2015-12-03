#论坛表情列表
## index.php
###Request请求参数（Method：POST）
```php
module string smiley（必填）
```

###Response
```json
{

    "Version": "1",
    "Charset": "GBK",
    "Variables": {
        "cookiepre": "Dfw4_2132_",
        "auth": "c892mNoAI57ZcojzStuBQNmNdXQ9WG6ZU8xFcRz9rlC2/3rugH2yePQ8Y0JGpJrAVCEExvTDiJtV7NwLwnLV",
        "saltkey": "f5CuswHc",
        "member_uid": "1",
        "member_username": "admin",
        "member_avatar": "http://localhost/discuz/uc_server/avatar.php?uid=1&size=small",
        "groupid": "1",
        "formhash": "5b6b5d8b",
        "ismoderator": null,
        "readaccess": "200",
        "notice": {
            "newpush": "0",
            "newpm": "0",
            "newprompt": "0",
            "newmypost": "0"
        },
        "smilies": [
            {
                "code": "/\\:loveliness\\:/",
                "image": "default/loveliness.gif"
            },
            {
                "code": "/\\:handshake/",
                "image": "default/handshake.gif"
            },
            {
                "code": "/\\:victory\\:/",
                "image": "default/victory.gif"
            },
            {
                "code": "/\\{\\:3_51\\:\\}/",
                "image": "grapeman/11.gif"
            }
        ]
    }
}
```

source/plugin/mobile/api/1/smiley.php
只保留default分组的表情