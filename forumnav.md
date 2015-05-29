#版块列表
## api/mobile/index.php?mobile=no&version=1&module=forumnav

###Request
```python
无
```
###Response
```json
{
    "Version": "1",
    "Charset": "GBK",
    "Variables": {
        "cookiepre": "Dfw4_2132_",
        "auth": null,
        "saltkey": "Pe8GwXHH",
        "member_uid": "0",
        "member_username": "",
        "member_avatar": "http://localhost/discuz/uc_server/avatar.php?uid=0&size=small",
        "groupid": "7",
        "formhash": "84bb16a3",
        "ismoderator": null,
        "readaccess": "1",
        "notice": {
            "newpush": "0",
            "newpm": "0",
            "newprompt": "0",
            "newmypost": "0"
        },
        "forums": [
            {
                "fid": "1",
                "type": "group",    //group=论坛分区
                "name": "Discuz!",
                "fup": "0",
                "status": "1"
            },
            {
                "fid": "38",
                "type": "group",
                "name": "版块1",
                "fup": "0",
                "status": "1"
            },
            {
                "fid": "2",
                "type": "forum",    //forum=论坛版块
                "name": "默认版块",
                "fup": "1",         //所属论坛分区id
                "status": "1"
            },
            {
                "fid": "36",
                "type": "forum",
                "name": "forum2",
                "fup": "1",
                "status": "1"
            },
            {
                "fid": "37",
                "type": "forum",
                "name": "forum3",
                "fup": "1",
                "status": "1"
            },
            {
                "fid": "39",
                "type": "forum",
                "name": "forum2-1",
                "fup": "38",
                "status": "1"
            },
            {
                "fid": "40",
                "type": "forum",
                "name": "forum2-2",
                "fup": "38",
                "status": "1"
            },
            {
                "fid": "41",
                "type": "sub",           //sub=论坛子版块
                "name": "subForum3",
                "fup": "2",             //所属论坛id
                "status": "1"
            },
            {
                "fid": "42",
                "type": "sub",
                "name": "subForum2",
                "fup": "2",
                "status": "1"
            },
            {
                "fid": "43",
                "type": "sub",
                "name": "subForum1",
                "fup": "2",
                "status": "1"
            }
        ]
    }

}
```