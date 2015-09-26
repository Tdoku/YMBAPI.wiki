#版块列表
## index.php

###Request请求参数（Method：POST）
```php
module string forumindex （必填）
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
        "member_email": null,
        "member_credits": "0",
        "setting_bbclosed": "",
        "group": {
            "groupid": "7",
            "grouptitle": "游客",
            "allowvisit": "1",
            "allowsendpm": "1",
            "allowinvite": "0",
            "allowmailinvite": "0",
            "allowpost": "0",
            "allowreply": "0",
            "allowpostpoll": "0",
            "allowpostreward": "0",
            "allowposttrade": "0",
            "allowpostactivity": "0",
            "allowdirectpost": "0",
            "allowgetattach": "0",
            "allowgetimage": "0",
            "allowpostattach": "0",
            "allowpostimage": "0",
            "allowvote": "0",
            "allowsearch": "19",
            "allowcstatus": "0",
            "allowinvisible": "0",
            "allowtransfer": "0",
            "allowsetreadperm": "0",
            "allowsetattachperm": "0",
            "allowposttag": "0",
            "allowhidecode": "0",
            "allowhtml": "0",
            "allowanonymous": "0",
            "allowsigbbcode": "0",
            "allowsigimgcode": "0",
            "allowmagics": "0",
            "allowpostdebate": "0",
            "allowposturl": "3",
            "allowrecommend": "0",
            "allowpostrushreply": "0",
            "allowcomment": "0",
            "allowcommentarticle": "0",
            "allowblog": "0",
            "allowdoing": "0",
            "allowupload": "0",
            "allowshare": "0",
            "allowblogmod": "0",
            "allowdoingmod": "0",
            "allowuploadmod": "0",
            "allowsharemod": "0",
            "allowcss": "0",
            "allowpoke": "0",
            "allowfriend": "0",
            "allowclick": "0",
            "allowmagic": "0",
            "allowstat": "0",
            "allowstatdata": "0",
            "allowviewvideophoto": "0",
            "allowmyop": "1",
            "allowbuildgroup": "0",
            "allowgroupdirectpost": "3",
            "allowgroupposturl": "0",
            "allowpostarticle": "0",
            "allowdownlocalimg": "0",
            "allowdownremoteimg": "0",
            "allowpostarticlemod": "0",
            "allowspacediyhtml": "0",
            "allowspacediybbcode": "0",
            "allowspacediyimgcode": "0",
            "allowcommentpost": "0",
            "allowcommentitem": "0",
            "allowcommentreply": "0",
            "allowreplycredit": "0",
            "allowsendallpm": "0",
            "allowsendpmmaxnum": "0",
            "allowmediacode": "0",
            "allowbegincode": "0",
            "allowat": "0",
            "allowsetpublishdate": "0",
            "allowfollowcollection": "0",
            "allowcommentcollection": "0",
            "allowcreatecollection": "0",
            "allowimgcontent": "0"
        },
        "catlist": [  //论坛分区列表
            {
                "fid": "1",  //分区fid
                "name": "Discuz!",  //分区名称
                "forums": [  //下属论坛fid
                    "2",
                    "36",
                    "37"
                ]
            },
            {
                "fid": "38",
                "name": "MyFenqu",
                "forums": [
                    "39",
                    "40"
                ]
            }
        ],
        "forumlist": [  //论坛列表
            {
                "fid": "2",          //论坛fid
                "name": "默认版块",   //论坛名称
                "threads": "2",    //帖子数
                "posts": "3",      //回复数
                "todayposts": "0",   //今日发帖数
                "description": "请不要在莉莉安女子学院里狂奔……你给我站住！！"  //论坛说明
            },
            {
                "fid": "36",
                "name": "forum2",
                "threads": "0",
                "posts": "0",
                "todayposts": "0",
                "description": "xxxx"
            },
            {
                "fid": "37",
                "name": "forum3",
                "threads": "0",
                "posts": "0",
                "todayposts": "0",
                "description": "xxxx"
            },
            {
                "fid": "39",
                "name": "forum2-1",
                "threads": "0",
                "posts": "0",
                "todayposts": "0",
                "description": "xxxx"
            },
            {
                "fid": "40",
                "name": "forum2-2",
                "threads": "0",
                "posts": "0",
                "todayposts": "0",
                "description": "xxxx"
            }
        ]
    }
}
```

Note:
引用 api/mobile/index.php?mobile=no&version=1&module=forumindex