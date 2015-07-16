@需增加上传附件
#发表回复
## api/mobile/index.php?mobile=no&version=1&module=sendreply&replysubmit=yes 
###Request
```python
subject string 回复标题，可以不填
message string 回复正文
tid  帖子id
formhash string formhash，具体值可在用户登录时获取
```
Response【发表成功】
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
        "tid": "3",
        "pid": "6"
    },
    "Message": {
        "messageval": "post_reply_succeed",
        "messagestr": "非常感谢，回复发布成功，现在将转入主题页，请稍候……[ 点击这里转入主题列表 ]"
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
        "tid": "3",
        "pid": "0"  //发表失败时，pid=0
    },
    "Message": {
        "messageval": "post_sm_isnull",
        "messagestr": "抱歉，您尚未输入标题或内容"
    }
}
```