#公共消息对话列表
## index.php
###Request请求参数（Method：POST）
```php
module string publicpm（必填）
subop string viewg（必填）
pmid int pmid（必填）
```

###Response
```json
{
    "Version": "1",
    "Charset": "GBK",
    "Variables": {
        "cookiepre": "ood9_2132_",
        "auth": "f2f2f3Tw7fUzx4V+vgzfd0L5DfQ8jsfkhkSOe6i4ZhpWSfDVJfEh4HH7Ev8IEWbUW0+4NgWeRguxYMaW7VsQ",
        "saltkey": "GCs5KlB6",
        "member_uid": "2",
        "member_username": "admin",
        "member_avatar": "http://localhost/uc_server/avatar.php?uid=2&size=small",
        "groupid": "10",
        "formhash": "7636b267",
        "ismoderator": null,
        "readaccess": "10",
        "notice": {
            "newpush": "0",
            "newpm": "0",
            "newprompt": "0",
            "newmypost": "0"
        },
        "list": [
            {
                "id": "2",
                "authorid": "1",
                "author": "admin",
                "dateline": "1445136243",
                "message": "<b>Discuz!X2公共消息机制的调整 - A5源码</b><br /> &nbsp; 最近总是有户反馈后台设置了QQ在线客服号码后，在前台点击在线客服，提示：抱歉，无法发起临时会话，您可以 添加对方为好友以发送消息。无法发起临时会话。那么这个如何处理呢方法如下：<br />\r\n&nbsp; &nbsp;&nbsp; &nbsp;&nbsp; &nbsp; 只是需要修改几个文件即可<br />\r\n&nbsp; &nbsp;&nbsp; &nbsp;&nbsp; &nbsp;source/module/forum/forum_viewthread.php<br />\r\n&nbsp; &nbsp;&nbsp; &nbsp;&nbsp; &nbsp;template/default/forum/trade_info.htm<br />\r\n&nbsp; &nbsp;&nbsp; &nbsp;&nbsp; &nbsp; template/default/common/footer.htm<br />\r\n&nbsp;&nbsp;找到这几个文件编辑<br />\r\n找到这行代码"
            }
        ],
        "count": "1",
        "perpage": null,
        "page": null,
        "pmid": null
    }
}
````

source/include/space/space_pm.php
L 120 Add $grouppms  = array($grouppm);
source/plugin/mobile/api/1/publicpm.php 