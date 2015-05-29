#论坛帖子列表
## api/mobile/index.php?mobile=no&version=1&module=forumdisplay&submodule=checkpost&orderby=dblastpost&fid={fid}&page={page}&tpp={pageSize}
###Request
```python
fid int 论坛id
page int 页码
tpp int 每页显示帖子数
```
###Response
```json
{
    "Version": "1",
    "Charset": "GBK",
    "Variables": {
        "cookiepre": "Dfw4_2132_",
        "auth": null,
        "saltkey": "HstSsGaR",
        "member_uid": "0",
        "member_username": "",
        "member_avatar": "http://localhost/discuz/uc_server/avatar.php?uid=0&size=small",
        "groupid": "7",
        "formhash": "711d66a4",
        "ismoderator": "0",
        "readaccess": "1",
        "notice": {
            "newpush": "0",
            "newpm": "0",
            "newprompt": "0",
            "newmypost": "0"
        },
        "allowperm": {
            "allowpost": "0",
            "allowreply": "0",
            "uploadhash": "a301c22863803f809ea89775ba64949b"
        },
        "forum": { //当前论坛信息
            "fid": "2",
            "fup": "1",
            "name": "默认版块",
            "threads": "2",
            "posts": "3",
            "autoclose": "0",
            "password": "0"
        },
        "group": {
            "groupid": "7",
            "grouptitle": "游客"
        },
        "forum_threadlist": [  //论坛帖子列表
            {
                "tid": "2",
                "readperm": "0",
                "author": "admin",
                "authorid": "1",
                "subject": "This is 精华帖",
                "dateline": "4&nbsp;天前",
                "lastpost": "4&nbsp;天前",
                "lastposter": "admin",
                "views": "1",
                "replies": "0",
                "digest": "1",  //1=精华帖
                "attachment": "0",
                "dbdateline": "1432566192",
                "dblastpost": "1432566192"
            },
            {
                "tid": "1",
                "readperm": "0",
                "author": "admin",
                "authorid": "1",
                "subject": "post1",
                "dateline": "4&nbsp;天前",
                "lastpost": "4&nbsp;天前",
                "lastposter": "admin",
                "views": "1",
                "replies": "1",
                "digest": "0",
                "attachment": "0",
                "dbdateline": "1432565030",
                "dblastpost": "1432565073"
            }
        ],
        "sublist": [  //子论坛列表
            {
                "fid": "41",
                "name": "subForum3",
                "threads": "0",
                "posts": "0",
                "todayposts": "0"
            },
            {
                "fid": "42",
                "name": "subForum2",
                "threads": "0",
                "posts": "0",
                "todayposts": "0"
            },
            {
                "fid": "43",
                "name": "subForum1",
                "threads": "0",
                "posts": "0",
                "todayposts": "0"
            }
        ],
        "tpp": "20",  //pagesize
        "page": "1"   //page
    }
}
```