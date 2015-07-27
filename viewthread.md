#帖子详情
##index.php

###Request请求参数（Method：POST）
```php
module string viewthread（必填）

tid int 帖子id （必填）
page int 页码 （默认＝1）
ppp int 每页显示帖子数 （默认＝10）

authorid int 要查看作者的uid
```
###Response
```json
{
    "Version": "1",
    "Charset": "GBK",
    "Variables": {
        "cookiepre": "Dfw4_2132_",
        "auth": "d607ZFaEJ7AzqU6pXjOYx8MzsoOpvY5xJAMNZ/JgtaKmjfHUUldfC7jDEqbwFAokoLeWweXyHNIoTtfR/gND",
        "saltkey": "HstSsGaR",
        "member_uid": "1",
        "member_username": "admin",
        "member_avatar": "http://localhost/discuz/uc_server/avatar.php?uid=1&size=small",
        "groupid": "1",
        "formhash": "f8924a2e",
        "ismoderator": "1",
        "readaccess": "200",
        "notice": {
            "newpush": "0",
            "newpm": "0",
            "newprompt": "0",
            "newmypost": "0"
        },
        "allowperm": {
            "allowpost": "1",
            "allowreply": "1",
            "allowupload": {
                "jpg": "-1",
                "jpeg": "-1",
                "gif": "-1",
                "png": "-1",
                "mp3": "-1",
                "txt": "-1",
                "zip": "-1",
                "rar": "-1",
                "pdf": "-1"
            },
            "attachremain": {
                "size": "-1",
                "count": "-1"
            },
            "uploadhash": "4ff0e834b4434ca977fc949412f21a75"
        },
        "thread": {
            "tid": "1",  //帖子id
            "fid": "2",  //论坛id
            "posttableid": "0", 
            "typeid": "0",  //帖子分类id
            "sortid": "0",  
            "readperm": "0",  //阅读权限
            "price": "0",    
            "author": "admin",   //帖子作者
            "authorid": "1",      //帖子作者uid
            "subject": "post1",   //帖子标题
            "dateline": "1432565030",
            "lastpost": "2015-5-29 22:32",  //最后回复时间
            "lastposter": "admin",   //最后回复用户名
            "views": "2",  //浏览数
            "replies": "2",  //回复数
            "displayorder": "0",  
            "highlight": "0",  
            "digest": "0",
            "rate": "0",
            "special": "0",
            "attachment": "0",  //附件数
            "moderated": "0",
            "closed": "0",  //是否已关闭。1=关闭，不允许回帖
            "stickreply": "0",
            "recommends": "0",
            "recommend_add": "0",
            "recommend_sub": "0",
            "heats": "1",
            "status": "32",
            "isgroup": "0",
            "favtimes": "0",
            "sharetimes": "0",
            "stamp": "-1",
            "icon": "20",
            "pushedaid": "0",
            "cover": "0",
            "replycredit": "0",
            "relatebytag": "0",
            "maxposition": "3",
            "bgcolor": "",
            "comments": "0",
            "hidden": "0",
            "threadtable": "forum_thread",
            "threadtableid": "0",
            "posttable": "forum_post",
            "allreplies": "2",
            "is_archived": "",
            "archiveid": "0",
            "subjectenc": "post1",
            "short_subject": "post1", //帖子标题（短）
            "recommendlevel": "0",
            "heatlevel": "0",
            "relay": "0"
        },
        "fid": "2",
        "postlist": [
            {
                "pid": "1",  //postid
                "tid": "1",  //帖子id
                "first": "1",  //楼层
                "author": "admin",  //作者用户名
                "authorid": "1",  //作者uid
                "dateline": "4&nbsp;天前",  //发表时间
                "message": "12323<br />\r\n23123123<br />\r\n3123123<br />\r\n<br />\r\n",  //帖子内容
                "anonymous": "0",
                "attachment": "0",  //附件数
                "status": "0",
                "username": "admin",
                "adminid": "1",
                "groupid": "1",
                "memberstatus": "0",
                "number": "1",  //楼层
                "dbdateline": "1432565030"
            },
            {
                "pid": "2",
                "tid": "1",
                "first": "0",
                "author": "admin",
                "authorid": "1",
                "dateline": "4&nbsp;天前",
                "message": "阿嘎嘎嘎",
                "anonymous": "0",
                "attachment": "0",
                "status": "1024",
                "username": "admin",
                "adminid": "1",
                "groupid": "1",
                "memberstatus": "0",
                "number": "2",
                "dbdateline": "1432565073"
            }
        ],
        "imagelist": [ ],
        "ppp": "2",  // post per page
        "setting_rewriterule": null,
        "setting_rewritestatus": "",
        "forum_threadpay": "",
        "cache_custominfo_postno": [
            "<sup>#</sup>",
            "楼主",
            "沙发",
            "板凳",
            "地板"
        ],
        "forum": {
            "password": "0"
        }
    }
}
```
Note
引用 api/mobile/index.php?mobile=no&version=1&module=viewthread&submodule=checkpost&tid={tid}&ppp={pageSize}&page={page}