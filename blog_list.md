#日志列表
## index.php
###Request请求参数（Method：POST）
```php
module string blog（必填）

uid int 要查看的用户的uid (默认=自己的）
page int 页码 （默认=1）
```

```json
{
    "Version":"1",
    "Charset":"GBK",
    "Variables":{
        "cookiepre":"EeqY_2132_",
        "auth":"dbcaaS23F4dDdt6jsr8U+HBW3H1Y6FMhDg0HxS4/W7TffP1losnJsLwNO4u/7ktD8CdkSHBjD/b1yVrNllq31+5y110",
        "saltkey":"OLWawS11",
        "member_uid":"135386",
        "member_username":"admin",
        "member_avatar":"http://localhost/uc_server/data/avatar/000/13/53/86_avatar_small.jpg",
        "groupid":"1",
        "formhash":"ff8e3e53",
        "ismoderator":null,
        "readaccess":"255",
        "notice":{
            "newpush":"0",
            "newpm":"0",
            "newprompt":"0",
            "newmypost":"0"
        },
        "bloglist":[
            {
                "uid":"135386",
                "blogid":"63058",
                "subject":"E5 【Final Stage】バニラ湾沖 ",
                "date":"2011-04-24"
            },
            {
                "uid":"135386",
                "blogid":"62874",
                "subject":"【Extra Operation】西方海域戦線 ステビア海 ",
                "date":"2011-04-21"
            }
        ],
        "page":"1"  //当前页数
    }
}
```


###plugin.php?id=ymb_api&module=bloglist&uid={uid}&p={p}
