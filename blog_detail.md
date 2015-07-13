###plugin.php?id=ymb_api&module=bloglist&blogid={blogid}
###Request请求参数（Method：GET）
```python
blogid int blogid（必填）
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
        "result": {  //无记录时result = null
            "blogid": "63058",
            "member_uid": "12345",
            "member_username": "ムギ師匠",
            "subject": "一日一唯梓",
            "message": "唯「あずにゃん、そろそろメンテナンスの時期だよ」 blog.livedoor.jp/lefre/archives/2519897.html#more tag:あずにゃんの一級整備士 ",
            "date": "2011-04-24"
        }
    }
}
```