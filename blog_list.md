@返回值需要加page
###plugin.php?id=ymb_api&module=bloglist&uid={uid}&p={p}

###Request请求参数（Method：GET）
```python
uid int 要查看的用户的uid (默认=自己的）
p int 页码（默认=1）
```
###Response
```json
{
    "Version": null,
    "Charset": "GBK",
    "Variables": {
        "cookiepre": "EeqY_2132_",
        "auth": "aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
        "saltkey": "Bpg09NWD",
        "member_uid": "12345",
        "member_username": "ムギ師匠",
        "member_avatar": "http://localhost/uc_server/data/avatar/000/13/53/86_avatar_small.jpg",
        "groupid": "1",
        "formhash": "7e98fbc5",
        "ismoderator": null,
        "readaccess": "255",
        "notice": {
            "newpush": "0",
            "newpm": "0",
            "newprompt": "0",
            "newmypost": "0"
        },
        "error_status": "0",
        "result": [
            {
                "uid": "135386",
                "blogid": "63058",
                "subject": "一日一唯梓",
                "date": "2011-04-24"
            },
            {
                "uid": "135386",
                "blogid": "62874",
                "subject": "一日一唯梓",
                "date": "2011-04-21"
            }
        ]
    }
}
```