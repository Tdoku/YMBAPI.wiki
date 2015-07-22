#删除帖子/删除回复
## index.php

###Request请求参数（Method：POST）
```php
module string modcp（必填）

delete int 值＝1 （必填）
fid int 帖子id（必填）
pid int 回复id（必填）
tid int 帖子id（必填）
formhash	 string formhash（必填）
```

###Response
```json
{
    "Version": "2",
    "Charset": "GBK",
    "Variables": {
        "cookiepre": "ood9_2132_",
        "auth": "44408rOoOA0tVlpai/wVdNGF7P0vwxLgsEOVPE7cZldZBokL8CHmV+DIO89D3rZTI0sR+vF+0rkqVMmdhvH5",
        "saltkey": "PQHFBDHv",
        "member_uid": "2",
        "member_username": "admin2",
        "member_avatar": "http://localhost/discuz/uc_server/avatar.php?uid=2&size=small",
        "groupid": "10",
        "formhash": "f713f3dd",
        "ismoderator": "0",
        "readaccess": "10",
        "notice": {
            "newpush": "0",
            "newpm": "0",
            "newprompt": "1",
            "newmypost": "0"
        }
    },
    "Message": {
        "messageval": "post_edit_delete_succeed",
        "messagestr": "主题删除成功 "
    }
}
```
###错误提示
```json
    "Message": {
        "messageval": "post_edit_nopermission",
        "messagestr": "抱歉，您没有权限编辑他人发表的帖子"
    }
    "Message": {
        "messageval": "post_edit_thread_already_reply",
        "messagestr": "对不起，您不能删除已经有回复的主题，请返回。"
    }
```
Note
引用 api/mobile/index.php?mobile=no&version=2&module=modcp&action=edit&editsubmit=yes