#帖子收藏列表
## index.php
###Request请求参数（Method：POST）
```php
module string myfavthread（必填）

page int 页码 （默认=1）
```

#论坛收藏列表
## index.php
###Request请求参数（Method：POST）
```php
module string myfavforum（必填）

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
                "dateline": "2015-11-30 00:03",   //收藏时间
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
```json【未登录提示】
{
    "Version": "1",
    "Charset": "GBK",
    "Variables": {
        "cookiepre": "ood9_2132_",
        "auth": null,
        "saltkey": "v40E0v80",
        "member_uid": "0",
        "member_username": "",
        "member_avatar": "http://localhost/dz32/uc_server/avatar.php?uid=0&size=small",
        "groupid": "7",
        "formhash": "aa2a5531",
        "ismoderator": null,
        "readaccess": "1",
        "notice": {
            "newpush": "0",
            "newpm": "0",
            "newprompt": "0",
            "newmypost": "0"
        },
        "list": null,
        "perpage": null,
        "count": null
    },
    "Message": {
        "messageval": "login_before_enter_home//1",
        "messagestr": "请先登录后才能继续浏览"
    }
}
```

##/test/source/plugin/mobile/api/1/myfavthread.php
L37 $list[$key]['dateline'] = dgmdate($list[$key]['dateline'] , 'dt');