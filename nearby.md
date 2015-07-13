@todo：返回要统计总人数+分页+用户头像+个人简介；无返回结果时result=null(?)

###根据用户坐标返回附近的人 plugin.php?id=ymb_api&module=get&lat={lat}&lon={lon}

###Request请求参数（Method：GET）
```python
lat float 维度（必填）
lon float 经度（必填）
```
###Response
```json
{
    "Version": null,
    "Charset": "GBK",
    "Variables": {
        "cookiepre": "ood9_2132_",
        "auth": "e3daqj0Xq4aUjXX5m9+zemDuRYZbN3e89TL5iBx+caMBakkDg3cwGo01+/eR/GPZrSxzp8q2eEuWP2FDjcSn",
        "saltkey": "U5yrzT24",
        "member_uid": "1",
        "member_username": "admin",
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
        },
        "error_status": "0",
        "result": [
            {
                "uid": "123345",
                "username": "定春",
                "distance": "18.24 KM"
            },
            {
                "uid": "223345",
                "username": "神乐",
                "distance": "38.59 KM"
            }
        ]
    }
}
```
###Response【错误提示】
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
        "result": {
            "error_status": "1",
            "result": "user_gender_not_set"
        }
    }
}
```