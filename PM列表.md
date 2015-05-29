#PM列表
##公共消息 api/mobile/index.php?mobile=no&version=1&module=publicpm
##个人消息 api/mobile/index.php?mobile=no&version=1&module=mypm

###Request
```python
无
```
###Response【个人消息】
```json
{
    "Version": "1",
    "Charset": "GBK",
    "Variables": {
        "cookiepre": "Dfw4_2132_",
        "auth": "44408rOoOA0tVlpai/wVdNGF7P0vwxLgsEOVPE7cZldZBokL8CHmV+DIO89D3rZTI0sR+vF+0rkqVMmdhvH5",
        "saltkey": "PQHFBDHv",
        "member_uid": "2",
        "member_username": "admin2",
        "member_avatar": "http://localhost/discuz/uc_server/avatar.php?uid=2&size=small",
        "groupid": "10",
        "formhash": "a769d959",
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
                "isnew": "1",
                "pmnum": "2",
                "lastupdate": "0",
                "lastdateline": "1432911833",
                "authorid": "1",
                "pmtype": "1",
                "subject": "hey",
                "members": "2",
                "dateline": "1432911833",
                "touid": "1",
                "pmid": "1",
                "lastauthorid": "1",
                "lastauthor": "admin",
                "lastsummary": "RH setup",
                "msgfromid": "1",
                "msgfrom": "admin",
                "message": "RH setup",
                "msgtoid": "1",
                "tousername": "admin"
            }
        ],
        "count": "1",
        "perpage": "15",
        "page": "1"
    }
}
```