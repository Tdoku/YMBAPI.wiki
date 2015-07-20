#发表主题
## index.php?version=1&module=newthread

###Request请求参数（Method：POST）
```php
subject string 帖子标题 （必填）
message string 帖子正文（必填）
fid int 论坛fid（必填）
formhash string formhash，具体值在每个接口中都有返回（必填）
typeid int 分类id，部分论坛必填。具体见forumdisplay接口Variables->threadtypes->required设定值
```
###Response【发表成功】
```json
{
    "Version": "1",
    "Charset": "GBK",
    "Variables": {
        "cookiepre": "Dfw4_2132_",
        "auth": "44408rOoOA0tVlpai/wVdNGF7P0vwxLgsEOVPE7cZldZBokL8CHmV+DIO89D3rZTI0sR+vF+0rkqVMmdhvH5",
        "saltkey": "PQHFBDHv",
        "member_uid": "2",
        "member_username": "admin2",
        "member_avatar": "http://localhost/discuz/uc_server/avatar.php?uid=2&size=small",
        "groupid": "10",
        "formhash": "a769d959",
        "ismoderator": "0",
        "readaccess": "10",
        "notice": {
            "newpush": "0",
            "newpm": "0",
            "newprompt": "1",
            "newmypost": "0"
        },
        "tid": "3", //发表成功时tid=帖子id
        "pid": "5"
    },
    "Message": {    //发表成功提示
        "messageval": "post_newthread_succeed",
        "messagestr": "非常感谢，您的主题已发布，现在将转入主题页，请稍候……[ 点击这里转入主题列表 ]"
    }
}
```
###Response【发表失败】
```json
{
    "Version": "1",
    "Charset": "GBK",
    "Variables": {
        "cookiepre": "Dfw4_2132_",
        "auth": "44408rOoOA0tVlpai/wVdNGF7P0vwxLgsEOVPE7cZldZBokL8CHmV+DIO89D3rZTI0sR+vF+0rkqVMmdhvH5",
        "saltkey": "PQHFBDHv",
        "member_uid": "2",
        "member_username": "admin2",
        "member_avatar": "http://localhost/discuz/uc_server/avatar.php?uid=2&size=small",
        "groupid": "10",
        "formhash": "a769d959",
        "ismoderator": "0",
        "readaccess": "10",
        "notice": {
            "newpush": "0",
            "newpm": "0",
            "newprompt": "1",
            "newmypost": "0"
        },
        "tid": null,  //发表失败时tid=null
        "pid": "0"
    },
    "Message": {      //发表失败提示
        "messageval": "post_message_tooshort",  //"post_sm_isnull"="抱歉，您尚未输入标题或内容"
        "messagestr": "抱歉，您的帖子小于 10 个字符的限制"  //错误提示
    }
}
```

Note
引用 api/mobile/index.php?mobile=no&version=1&module=newthread&topicsubmit=yes 