#帖子收藏列表
## api/mobile/index.php?mobile=no&version=1&module=myfavthread&page={page}
## api/mobile/index.php?mobile=no&version=1&module=myfavforum&page={page}  //论坛收藏列表
###Request请求参数（Method：GET）

```python
page int 页码 （默认=1）
```
###Response
```json
{
    "Version": "1",
    "Charset": "GBK",
    "Variables": 
{
    "cookiepre": "EeqY_2132_",
    "auth": "xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",
    "saltkey": "Bpg09NWD",
    "member_uid": "123456",
    "member_username": "ムギ師匠",
    "member_avatar": "http://ceshi.yamibo.com/uc_server/data/avatar/000/13/53/86_avatar_small.jpg",
    "groupid": "1",
    "formhash": "7e98fbc5",
    "ismoderator": null,
    "readaccess": "255",
    "notice": 
{
    "newpush": "0",
    "newpm": "0",
    "newprompt": "0",
    "newmypost": "0"
},
"list": 
[
            {
                "favid": "206149",      //收藏id
                "uid": "135386",        //uid
                "id": "169948",         //id，配合idtype使用
                "idtype": "tid",        //id类型：tid=帖子id
                "spaceuid": "0",        
                "title": "【Vocaloid】【巡初】Never Alone.（10.18更新第九章/67L）", //帖子标题
                "description": "",      
                "dateline": "1350915733",   //收藏时间
                "icon": "<img src=\"static/image/feed/thread.gif\" alt=\"thread\" class=\"t\" /> ",
                "url": "forum.php?mod=viewthread&tid=169948", 
                "replies": "152",       //帖子回复数
                "author": "sywinty"     //帖子作者用户名

            },
            {
                "favid": "203470",
                "uid": "135386",
                "id": "150090",
                "idtype": "tid",
                "spaceuid": "0",
                "title": "【巡初/向日葵】9/2-1L结语/最后的番外-右肩之蝶（R18向）-世界第一公主殿下生日快乐",
                "description": "",
                "dateline": "1348956247",
                "icon": "<img src=\"static/image/feed/thread.gif\" alt=\"thread\" class=\"t\" /> ",
                "url": "forum.php?mod=viewthread&tid=150090",
                "replies": "580",
                "author": "病弱攻君"
            }
        ],
        "perpage": "20",        //每页显示数，固定=20
        "count": "21"           //总记录数
    }
}
```