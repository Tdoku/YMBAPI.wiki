#日志详情
## index.php
###Request请求参数（Method：POST）
```php
module string blog（必填）

op string view（必填）
blogid int 要查看的blogid （必填）
```
###请求示例：module=blog&op=view&blogid=1234

```json
{
    "Version":"1",
    "Charset":"GBK",
    "Variables":{
        "cookiepre":"EeqY_2132_",
        "auth":"dbcaaSM9FcdDdt6jsr8U+HBW3H1Y6FMhDg0HxS4/W7TffP1losnJsLwNO4u/7ktD8CdkSHBjD/b1yVrNllq31+5y110",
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
        "bloginfo":{
            "blogid":"63058",
            "uid":"135386",
            "username":"admin",
            "subject":"西方海域戦線 ステビア海 ",
            "message":"神通、雪風、三日月、皐月、浜風、天津风
中路道中两战走完扬陆点进BOSS",
            "date":"2015-11-24"
        }
    }
}
```