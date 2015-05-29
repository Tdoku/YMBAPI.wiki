#发表主题
## api/mobile/index.php?mobile=no&version=1&module=newthread&topicsubmit=yes 
###Request
```python
subject string 帖子标题
message string 帖子正文
fid int 论坛id
formhash string formhash，具体值可在用户登录时获取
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
    "Message": {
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
    "Message": {
        "messageval": "post_message_tooshort",
        "messagestr": "抱歉，您的帖子小于 10 个字符的限制"  //错误提示
    }
}
```