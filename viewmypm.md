#个人消息对话列表
## index.php
###Request请求参数（Method：POST）
```php
module string mypm（必填）
subop string view（必填）

touid int 对方uid
page int 页码
```

###Response
```json
{
    "Version": "1",
    "Charset": "GBK",
    "Variables": {
        "cookiepre": "ood9_2132_",
        "auth": "8c83igBcLY6vLGeDREkJTODeQdSzWNmEP2Ydh27CiUTi0+i/P43f9q3KY7lPCrR21unR971glW11xUQ8Zwr7",
        "saltkey": "Tr471oeJ",
        "member_uid": "2",
        "member_username": "userA",
        "member_avatar": "http://localhost/uc_server/avatar.php?uid=2&size=small",
        "groupid": "10",
        "formhash": "30583916",
        "ismoderator": null,
        "readaccess": "10",
        "notice": {
            "newpush": "0",
            "newpm": "0",
            "newprompt": "1",
            "newmypost": "0"
        },
        "list": [
            {
                "plid": "1",
                "authorid": "2",
                "pmtype": "1",
                "subject": "111111",
                "members": "2",
                "dateline": "1437065659",
                "pmid": "4",
                "message": "test333333",
                "touid": "1",
                "author": "userA",
                "msgfromid": "2",
                "msgfrom": "userA",
                "msgtoid": "1"
            },
            {
                "plid": "1",
                "authorid": "1",
                "pmtype": "1",
                "subject": "111111",
                "members": "2",
                "dateline": "1444964860",
                "pmid": "6",
                "message": "Laravel makes connecting with databases and running queries extremely simple. The database configuration for your application is located at config/database.php. In this file you may define all of your database connections, as well as specify which connection should be used by default. Examples for all of the supported database systems are provided in this file.",
                "touid": "2",
                "author": "admin",
                "msgfromid": "1",
                "msgfrom": "admin",
                "msgtoid": "2"
            }
        ],
        "count": "2",
        "perpage": "5",
        "page": "1",
        "pmid": "4"
    }
}
````