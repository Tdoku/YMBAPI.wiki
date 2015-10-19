#删除PM
#删除指定个人消息
## index.php
###Request请求参数（Method：POST）
```php
module string sendpm （必填）
op string delete （必填）
pmid int 要删除的pmid（必填）
formhash string formhash（必填）
```

#删除指定公共消息
## index.php
###Request请求参数（Method：POST）
```php
module string sendpm （必填）
op string delete （必填）
gpmid int 要删除的pmid（必填）
formhash string formhash（必填）
```

#删除个人消息对话列表
## index.php
###Request请求参数（Method：POST）
```php
module string sendpm （必填）
op string delete （必填）
touid int 要删除的对话列表的touid（必填）
formhash string formhash（必填）
```

##Response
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
        "pmid": "1"
    },
    "Message": {
        "messageval": "delete_pm_success",
        "messagestr": "进行的短消息操作成功 "
    }
}
```
```json
    "Message": {
        "messageval": "this_message_could_note_be_option",
        "messagestr": "抱歉，您的操作有误"
    }
```
Note
引用 api/mobile/index.php?mobile=no&version=1&module=sendpm&op=delete&formhash={formhash}&deletepm_pmid[]={pmid}