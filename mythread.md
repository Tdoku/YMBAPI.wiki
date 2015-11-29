#我的帖子
##index.php
###Request请求参数（Method：POST）

```php
module string mythread （必填）

type string thread  （必填）
page int 页码
ppt int 每页显示条数（默认=10条）
```

###Response
```json
{
    "Version": "1",
    "Charset": "GBK",
    "Variables": {
        "cookiepre": "ood9_2132_",
        "auth": "0f99GrTxp4Wjj8asd4mmD1UqB0eqLHtFy9iRWuMdbM/yg46mi844T0VbvWGxyRZfHR/uGEZFDJ6GaIrMSECP",
        "saltkey": "qdkSCFNn",
        "member_uid": "1",
        "member_username": "admin",
        "member_avatar": "http://localhost/dz32/uc_server/avatar.php?uid=1&size=small",
        "groupid": "1",
        "formhash": "f1511567",
        "ismoderator": null,
        "readaccess": "200",
        "notice": {
            "newpush": "0",
            "newpm": "0",
            "newprompt": "0",
            "newmypost": "0"
        },
        "data": [
            {
                "tid": "8",
                "fid": "2",
                "posttableid": "0",
                "typeid": "0",
                "sortid": "0",
                "readperm": "0",
                "price": "0",
                "author": "admin",
                "authorid": "1",
                "subject": "11",
                "dateline": "7&nbsp;天前",
                "lastpost": "7&nbsp;天前",
                "lastposter": "admin",
                "views": "0",
                "replies": "0",
                "displayorder": "0",
                "highlight": "",
                "digest": "0",
                "rate": "0",
                "special": "0",
                "attachment": "0",
                "moderated": "0",
                "closed": "0",
                "stickreply": "0",
                "recommends": "0",
                "recommend_add": "0",
                "recommend_sub": "0",
                "heats": "0",
                "status": "1024",
                "isgroup": "0",
                "favtimes": "0",
                "sharetimes": "0",
                "stamp": "-1",
                "icon": "-1",
                "pushedaid": "0",
                "cover": "0",
                "replycredit": "0",
                "relatebytag": "0",
                "maxposition": "0",
                "bgcolor": "",
                "comments": "0",
                "hidden": "0",
                "lastposterenc": "admin",
                "multipage": "",
                "recommendicon": "",
                "new": "0",
                "heatlevel": "0",
                "moved": "0",
                "icontid": "8",
                "folder": "common",
                "weeknew": "",
                "istoday": "0",
                "dbdateline": "1437403054",
                "dblastpost": "1437403054",
                "id": "normalthread_8",
                "rushreply": "0"
            },
            {
                "tid": "1",
                "fid": "2",
                "posttableid": "0",
                "typeid": "0",
                "sortid": "0",
                "readperm": "0",
                "price": "0",
                "author": "admin",
                "authorid": "1",
                "subject": "我的帖子标题",
                "dateline": "2015-7-7",
                "lastpost": "7&nbsp;天前",
                "lastposter": "admin",
                "views": "9",
                "replies": "9",
                "displayorder": "0",
                "highlight": "",
                "digest": "0",
                "rate": "0",
                "special": "0",
                "attachment": "0",
                "moderated": "1",
                "closed": "0",
                "stickreply": "0",
                "recommends": "0",
                "recommend_add": "0",
                "recommend_sub": "0",
                "heats": "1",
                "status": "0",
                "isgroup": "0",
                "favtimes": "1",
                "sharetimes": "0",
                "stamp": "-1",
                "icon": "20",
                "pushedaid": "0",
                "cover": "0",
                "replycredit": "0",
                "relatebytag": "1437406505\t",
                "maxposition": "10",
                "bgcolor": "",
                "comments": "0",
                "hidden": "0",
                "lastposterenc": "admin",
                "multipage": "&nbsp;...<a href=\"forum.php?mod=viewthread&tid=1&amp;extra=&amp;page=2\">2</a>",
                "pages": "2",
                "recommendicon": "",
                "new": "0",
                "heatlevel": "0",
                "moved": "0",
                "icontid": "1",
                "folder": "common",
                "weeknew": "",
                "istoday": "0",
                "dbdateline": "1436278864",
                "dblastpost": "1437404625",
                "id": "normalthread_1",
                "rushreply": "0"
            }
        ],
        "perpage": "50"
    }
}
```


###未登录提示
```json
{
    "Version": "1",
    "Charset": "GBK",
    "Variables": {
        "cookiepre": "EeqY_2132_",
        "auth": null,
        "saltkey": "qk70S8gj",
        "member_uid": "0",
        "member_username": "",
        "member_avatar": "http://www.yamibo.com/uc_server/data/avatar/000/00/00/00_avatar_small.jpg",
        "groupid": "7",
        "formhash": "1df715c3",
        "ismoderator": null,
        "readaccess": "1",
        "notice": {
            "newpush": "0",
            "newpm": "0",
            "newprompt": "0",
            "newmypost": "0"
        },
        "data": null,
        "perpage": "50"
    },
    "Message": {
        "messageval": "to_login//1",
        "messagestr": "您需要先登录才能继续本操作"
    }
}
```