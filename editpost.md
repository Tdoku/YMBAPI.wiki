#编辑帖子/ 编辑回复
## index.php

###Request请求参数（Method：POST）
```php
module string modcp（必填）

fid int 论坛id（必填）
tid int 帖子id（必填）
pid int 回复id（必填）
formhash	 string formhash （必填）
subject	string 帖子标题 （发帖时必填）
message	string 帖子正文 （必填）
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
        "formhash": "6c1361e9",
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
        "messageval": "post_edit_succeed", //
        "messagestr": "帖子编辑成功，现在将转入主题页，请稍候……[ 点击这里转入主题列表 ]"
    }
}
```

###Message错误项：
```json
    "Message": {
        "messageval": "post_edit_nopermission",
        "messagestr": "抱歉，您没有权限编辑他人发表的帖子"
    }
    "Message": {
        "messageval": "thread_nonexistence",
        "messagestr": "抱歉，指定的主题不存在或已被删除或正在被审核"
    }
    "Message": {
        "messageval": "post_nonexistence",
        "messagestr": "帖子不存在"
    }
    "Message": {
        "messageval": "post_sm_isnull",
        "messagestr": "抱歉，您尚未输入标题或内容"
    }
```

Note
引用 api/mobile/index.php?mobile=no&version=2&module=modcp&action=edit&editsubmit=yes