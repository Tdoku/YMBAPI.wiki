#论坛帖子列表
##index.php

###Request请求参数（Method：POST）
```php
module string forumdisplay（必填）

fid int 论坛id （必填）
page int 页码 （默认=1）
tpp int 每页显示帖子数（默认=10）
filter string digest=精华/typeid=帖子分类
typeid int 帖子分类id : filter=typeid&typeid={typeid}
digest int 1 筛选精华帖时需要带此参数 : filter=digest&digest=1
```
###Response
```json
{
    "Version": "1",
    "Charset": "GBK",
    "Variables": {
        "cookiepre": "EeqY_2132_",
        "auth": null,    //未登录时=null
        "saltkey": "Bpg09NWD",
        "member_uid": "0",      //未登录时 uid=0
        "member_username": "",
        "member_avatar": "http://localhost/uc_server/data/avatar/000/00/00/00_avatar_small.jpg",
        "groupid": "7",
        "formhash": "56086378",
        "ismoderator": "0",  //是否管理员：1=是，0=否
        "readaccess": "1",   //用户阅读权限
        "notice": {
            "newpush": "0",
            "newpm": "0",
            "newprompt": "0",
            "newmypost": "0"
        },
        "allowperm": {  //用户权限
            "allowpost": "0",   //是否可以发帖：0=不允许，1=允许
            "allowreply": "0",   //是否可以回复：0=不允许，1=允许"
            uploadhash": "477699bdaeca8eb2ee7634a843003bb1"
        },
        "forum": {
            "fid": "33",    //帖子id
            "rules": "【十周年】<br />\r\n<a href=\"http://www.abc.com/thread-214195-1-1.html\" target=\"_blank\"><img id=\"aimg_d897z\"  class=\"zoom\" src=\"http://ww4.sinaimg.cn/mw1024/628a267egw1ekt3sjq5szj20rq0c6ads.jpg\"   border=\"0\" alt=\"\" /></a><br />\r\n点图参与征集【名场面】活动<br />\r\n<br />\r\n<a href=\"http://www.abc.com/thread-212882-1-1.html\" target=\"_blank\">&gt;&gt;回顾十周年视频点此&lt;&lt;</a><br />\r\n<br />\r\n<a href=\"http://www.abc.com/thread-181470-1-1.html\" target=\"_blank\">【主流免費外鏈相冊推薦（內含有使用教程）】<br />\r\n水区不要使用附件传图片，请把宝贵空间留给更有意义的资源！</a><br />\r\n请大家管理好自己的帐号，设置高强度且便于记忆的密码！版规可以<a href=\"http://www.abc.com/thread-162019-1-1.html\" target=\"_blank\">点击这里</a>",    //版规，带html代码
            "fup": "2",
            "name": "灌水區",     //板块名称
            "threads": "49508",  //板块总帖数
            "posts": "1710292",  //板块总回复数
            "autoclose": "0",
            "password": "0"
        },
        "group": {
            "groupid": "7",
            "grouptitle": "遊客"
        },
        "forum_threadlist": [  //帖子列表
            {
                "tid": "162019",  //帖子id
                "typeid":"1",  //主题分类id
                "readperm": "0",  //阅读权限
                "author": "melly",  //帖子作者用户名
                "authorid": "956",  //帖子作者uid
                "subject": "水區版規（2012/10/05）",  //帖子标题
                "dateline": "2012-6-3 21:08",  //发表时间
                "lastpost": "2014-10-2 21:17",  //最后回复时间
                "lastposter": "俞小白",  //最后回复用户名
                "views": "33241",  //点击数
                "replies": "118",  //回复数
                "digest": "0",  //是否精华贴
                "attachment": "0",  //帖子附件数
                "dbdateline": "1338728895",  //发表时间戳(?)
                "dblastpost": "1412255848"  //最后回复时间戳(?)
            },
            {
                "tid": "214767",
                "typeid":"2",
                "readperm": "0",
                "author": "yun82010",
                "authorid": "131747",
                "subject": "eeeeeeeeeeeeeeeeeeeeeee",
                "dateline": "2015-5-21 10:15",
                "lastpost": "2015-5-21 10:15",
                "lastposter": "yun82010",
                "views": "37",
                "replies": "0",
                "digest": "0",
                "attachment": "0",
                "dbdateline": "1432174537",
                "dblastpost": "1432174537"
            },
            {
                "tid": "214766",
                "typeid":"0",
                "readperm": "0",
                "author": "yun82010",
                "authorid": "131747",
                "subject": "測試測試阿阿阿阿阿",
                "dateline": "2015-2-17 11:26",
                "lastpost": "2015-2-17 11:26",
                "lastposter": "yun82010",
                "views": "63",
                "replies": "0",
                "digest": "0",
                "attachment": "0",
                "dbdateline": "1424143609",
                "dblastpost": "1424143609"
            }
        ],
        "sublist": [  //子论坛列表
            {
                "fid": "47",
                "name": "大圖書館",
                "threads": "61",
                "posts": "2587",
                "todayposts": "0"

            },
            {

                "fid": "34",
                "name": "根室纪念馆",
                "threads": "167",
                "posts": "9672",
                "todayposts": "0"
            }
        ],
        "tpp": "10",  //每页显示帖子数
        "page": "1",  //每页显示帖子数
        "threadtypes": {  //板块主题分类
            "required": "1", //是否必选："" = 否，1=是
            "listable": "1",
            "prefix": "1",
            "types": { //主题分类数据
                "108": "转载",
                "109": "其它",
                "110": "原创百合",
                "111": "原创非百合",
                "112": "轻cos",
                "113": "漫展活动",
                "129": "其它",
                "131": "音乐",
                "132": "自唱",
                "133": "电影",
                "134": "戏剧",
                "135": "新闻",
                "226": "公告"
            },
            "icons": {
                "108": "",
                "109": "",
                "110": "",
                "111": "",
                "112": "",
                "113": "",
                "129": "",
                "131": "",
                "132": "",
                "133": "",
                "134": "",
                "135": "",
                "226": ""
            },
            "moderators": {
                "108": null,
                "109": null,
                "110": null,
                "111": null,
                "112": null,
                "113": null,
                "129": null,
                "131": null,
                "132": null,
                "133": null,
                "134": null,
                "135": null,
                "226": "0"
            }
        }
    }
}
```

Note:
列表
api/mobile/index.php?mobile=no&version=1&module=forumdisplay&submodule=checkpost&orderby=dblastpost&fid={fid}&page={page}&tpp={pageSize}

精华
api/mobile/index.php?mobile=no&version=1&module=forumdisplay&submodule=checkpost&orderby=dblastpost&fid={fid}&page={page}&tpp={pageSize}**&filter=digest&digest=1**

分类浏览
api/mobile/index.php?mobile=no&version=1&module=forumdisplay&submodule=checkpost&orderby=dblastpost&fid={fid}&page={page}&tpp={pageSize}**&filter=typeid&typeid={typeid}**

Note：
*返回增加typeid
source/plugin/mobile/api/1/forumdisplay.php L47增加typeid

*typeid list debug
source/module/forum/forum_forumdisplay.php  L378
if(!IN_MOBILE)     $query_string = substr($query_string, (strpos($query_string, "&") + 1));