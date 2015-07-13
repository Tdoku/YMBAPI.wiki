@todo：返回要统计总人数+分页；无返回结果时result=null(?)

###根据用户坐标返回附近的人 plugin.php?id=ymb_api&module=get&lat={lat}&lon={lon}

###Request请求参数（Method：GET）
```python
lat float 维度（必填）
lon float 经度（必填）
```
###Response
```json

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