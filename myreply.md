#我的回复
##index.php
###Request请求参数（Method：POST）

```php
module string mythread （必填）

type string reply（必填）
page int 页码
ppt int 每页显示条数（默认=10条）
```

###Response
```json
{
    "Version":"1",
    "Charset":"GBK",
    "Variables":{
        "cookiepre":"EeqY_2132_",
        "auth": "0f99GrTxp4Wjj8asd4mmD1UqB0eqLHtFy9iRWuMdbM/yg46mi844T0VbvWGxyRZfHR/uGEZFDJ6GaIrMSECP",
        "saltkey": "qdkSCFNn",
        "member_uid": "1",
        "member_username": "admin",
        "member_avatar": "http://localhost/dz32/uc_server/avatar.php?uid=1&size=small",
        "groupid":"1",
        "formhash":"ff8e3e53",
        "ismoderator":null,
        "readaccess":"255",
        "notice":{
            "newpush":"0",
            "newpm":"0",
            "newprompt":"0",
            "newmypost":"0"
        },
        "data":[
            {
                "tid":"239540",
                "fid":"33",
                "posttableid":"0",
                "typeid":"0",
                "sortid":"0",
                "readperm":"0",
                "price":"0",
                "author":"锦色无梦",
                "authorid":"77752",
                "subject":"【二刷通贩】艦これ赤翔鹤/翔赤城同人小说+插画合同志《漱石枕流》（10.06更新",
                "dateline":"2015-9-21 11:07",
                "lastpost":"2015-10-6 22:01",
                "lastposter":"米田未来",
                "views":"931",
                "replies":"16",
                "displayorder":"0",
                "highlight":" style="font-weight: bold;"",
                "digest":"0",
                "rate":"1",
                "special":"0",
                "attachment":"0",
                "moderated":"0",
                "closed":"0",
                "stickreply":"0",
                "recommends":"0",
                "recommend_add":"0",
                "recommend_sub":"0",
                "heats":"24",
                "status":"32",
                "isgroup":"0",
                "favtimes":"4",
                "sharetimes":"0",
                "stamp":"-1",
                "icon":"-1",
                "pushedaid":"0",
                "cover":"0",
                "replycredit":"0",
                "relatebytag":"1447497155 214538,214491,213527,212397,212396,211915,210618,208963,208881,208575",
                "maxposition":"17",
                "bgcolor":"",
                "comments":"0",
                "hidden":"0",
                "lastposterenc":"%C3%D7%CC%EF%CE%B4%C0%B4",
                "multipage":" ...<a href="forum.php?mod=viewthread&tid=239540&extra=&page=2">2</a>",
                "pages":"2",
                "recommendicon":"",
                "new":"0",
                "heatlevel":"0",
                "moved":"0",
                "icontid":"239540",
                "folder":"common",
                "weeknew":"",
                "istoday":"0",
                "dbdateline":"1442804839",
                "dblastpost":"1444140073",
                "id":"normalthread_239540",
                "rushreply":"0"
            },
            {
                "tid":"217810",
                "fid":"44",
                "posttableid":"0",
                "typeid":"262",
                "sortid":"0",
                "readperm":"0",
                "price":"0",
                "author":"Akari",
                "authorid":"27",
                "subject":"艦隊これくしょん -艦これ-集中讨论帖【活动结束开始统计分数喽】",
                "dateline":"2014-12-17 14:53",
                "lastpost":"2015-10-7 01:59",
                "lastposter":"kay_l",
                "views":"12508",
                "replies":"791",
                "displayorder":"0",
                "highlight":"",
                "digest":"0",
                "rate":"0",
                "special":"0",
                "attachment":"2",
                "moderated":"1",
                "closed":"0",
                "stickreply":"0",
                "recommends":"0",
                "recommend_add":"0",
                "recommend_sub":"0",
                "heats":"234",
                "status":"32",
                "isgroup":"0",
                "favtimes":"5",
                "sharetimes":"0",
                "stamp":"-1",
                "icon":"-1",
                "pushedaid":"0",
                "cover":"0",
                "replycredit":"0",
                "relatebytag":"1444292587 228818,228359,225435,223740,222280,221993,221164,219129,217809,214791",
                "maxposition":"796",
                "bgcolor":"",
                "comments":"0",
                "hidden":"0",
                "lastposterenc":"kay_l",
                "multipage":" ...<a href="forum.php?mod=viewthread&tid=217810&extra=&page=2">2</a><a href="forum.php?mod=viewthread&tid=217810&extra=&page=3">3</a><a href="forum.php?mod=viewthread&tid=217810&extra=&page=4">4</a><a href="forum.php?mod=viewthread&tid=217810&extra=&page=5">5</a><a href="forum.php?mod=viewthread&tid=217810&extra=&page=6">6</a>..<a href="forum.php?mod=viewthread&tid=217810&extra=&page=80">80</a>",
                "pages":"80",
                "recommendicon":"",
                "new":"0",
                "heatlevel":"3",
                "moved":"0",
                "icontid":"217810",
                "folder":"common",
                "weeknew":"",
                "istoday":"0",
                "dbdateline":"1418799227",
                "dblastpost":"1444154396",
                "id":"normalthread_217810",
                "rushreply":"0"
            }
        ],
        "perpage":"2"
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