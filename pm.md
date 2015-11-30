#个人消息列表
## index.php
###Request请求参数（Method：POST）
```php
module string mypm（必填）

page int 页码（默认=1）
```

#公共消息列表 
## index.php
###Request请求参数（Method：POST）
```php
module string publicpm（必填）

page int 页码（默认=1）
```

###Response【个人消息】
```json
{
    "Version": "1",
    "Charset": "GBK",
    "Variables": 
{
    "cookiepre": "EeqY_2132_",
    "auth": "44408rOoOA0tVlpai/wVdNGF7P0vwxLgsEOVPE7cZldZBokL8CHmV+DIO89D3rZTI0sR+vF+0rkqVMmdhvH5",
    "saltkey": "Bpg09NWD",
    "member_uid": "135386",
    "member_username": "むぎ師匠",
    "member_avatar": "http://localhost/uc_server/data/avatar/000/13/53/86_avatar_small.jpg",
    "groupid": "1",
    "formhash": "7e98fbc5",
    "ismoderator": null,
    "readaccess": "255",
    "notice": 
{
    "newpush": "0",
    "newpm": "0",
    "newprompt": "0",
    "newmypost": "0"
},
"list":   //对话列表
[
            {
                "plid": "50373",
                "isnew": "0",  //是否有新消息：0=否，1=是
                "pmnum": "2",  //对话中消息数
                "lastupdate": "0",
                "lastdateline": "1299176323",  //最后消息发送时间
                "authorid": "12345",  //发件人uid
                "pmtype": "1",   
                "members": "2",
                "dateline": "1299176323",  //
                "touid": "54093",  //对方uid
                "pmid": "50373",   //pmid
                "lastauthorid": "54093",  //最后发送人uid
                "lastauthor": "abcd",  //最后发送人用户名
                "lastsummary": "谢谢啦",  //最后发送消息内容摘要
                "msgfromid": "54093",   //Message from uid
                "msgfrom": "abcd",      //Message from 用户名
                "message": "谢谢啦",     //消息内容
                "msgtoid": "54093",     //Message to uid
                "tousername": "abcd"    //Message to 用户名
            }
        ],
        "count": "10",  //消息总数
        "perpage": "15",  //每页显示数，固定=15
        "page": "2"  //当前页码
    }
}
```

###Response【公共消息】
```json
{
    "Version": "1",
    "Charset": "GBK",
    "Variables": {
    "cookiepre": "EeqY_2132_",
    "auth": "44408rOoOA0tVlpai/wVdNGF7P0vwxLgsEOVPE7cZldZBokL8CHmV+DIO89D3rZTI0sR+vF+0rkqVMmdhvH5",
    "saltkey": "yBVcCvvT",
    "member_uid": "135386",
    "member_username": "むぎ師匠",
    "member_avatar": "http://localhost/uc_server/data/avatar/000/13/53/86_avatar_small.jpg",
    "groupid": "1",
    "formhash": "cbc47d73",
    "ismoderator": null,
    "readaccess": "255",
    "notice": 
{
    "newpush": "0",
    "newpm": "0",
    "newprompt": "0",
    "newmypost": "0"

},
"list": 
[
            {
                "id": "38",     //pmid
                "authorid": "1",    //发送者uid
                "author": "管理员",     //发送者用户名
                "dateline": "1435761980",   //发送时间
                "message": "近期有骚扰专业户出现请各位会员提高警惕 &nbsp; 目前被投诉会员。\r\n\r\n经查该会员给大量人"  //消息内容

            },
            {
                "id": "10",
                "authorid": "2",
                "author": "管理员2",
                "dateline": "1365306261",
                "message": "请修改密码并添加安全提问。 &nbsp; 各位好，近期论坛盗号现象非常严重。鉴于此，建议各位会员立刻修改账户"
            }
        ],
        "count": "2",
        "perpage": "15",
        "page": "2"
    }
}
````
＃/source/plugin/mobile/api/1/publicpm.php L26
$offset = ($GLOBALS['page'] -1)*$GLOBALS['perpage'];
$gpms = array_slice($GLOBALS['grouppms'], $offset, $GLOBALS['perpage']);
L29
'list' => mobile_core::getvalues($gpms, array('/^\d+$/'), array('id', 'authorid', 'author', 'dateline', 'message')),

Note
引用 api/mobile/index.php?mobile=no&version=1&module=mypm&page={page}
引用 api/mobile/index.php?mobile=no&version=1&module=publicpm&page={page}