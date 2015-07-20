#发送消息
## index.php?module=sendpm

###Request请求参数（Method：POST）
```php
touid int  接受者uid （必填）
message	string 消息内容 （必填）
formhash	 string formhash （必填）
```

###Response
```json
{
    "Version": "1",
    "Charset": "GBK",
    "Variables": {
        "cookiepre": "ood9_2132_",
        "auth": "aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
        "saltkey": "Bpg09NWD",
        "member_uid": "123456",
        "member_username": "ムギ師匠",
        "member_avatar": "http://localhost/dz32/uc_server/avatar.php?uid=1&size=small",
        "groupid": "1",
        "formhash": "f713f3dd",
        "ismoderator": null,
        "readaccess": "10",
        "notice": {
            "newpush": "0",
            "newpm": "0",
            "newprompt": "1",
            "newmypost": "0"
        },
        "pmid": "2"  
    },
    "Message": {
        "messageval": "do_success",
        "messagestr": "操作成功 "
    }
}
```
##失败提示
```json
    "Message": {  //PMid＝0
        "messageval": "message_can_not_send_9",
        "messagestr": "收件人为空或对方屏蔽了您的短消息"
    }
    "Message": {  //PMid＝null
        "messageval": "unable_to_send_air_news",
        "messagestr": "抱歉，不能发送空消息"
    }
    "Message": { //PMid＝0
        "messageval": "message_bad_touid",
        "messagestr": "抱歉，用户不存在或被冻结，请检查用户uid是否正确"
    }
    "Message": {  //PMid＝null
        "messageval": "message_can_not_send_2",
        "messagestr": "两次发送短消息太快，请稍候再发送"
    }
```
Note
引用 api/mobile/index.php?mobile=no&version=1&module=sendpm&pmsubmit=yes