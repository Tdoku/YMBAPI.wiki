#根据用户坐标返回附近的人。传入经纬度坐标时，根据经纬度坐标搜索附近的人；未传入坐标时，根据历史坐标搜索。
## index.php

###Request请求参数（Method：POST）
```php
module string lbs（必填）
sousa string get（必填）

page int 页码
lat float 维度
lon float 经度
```
###Response
```json
{
    "Version": "1",
    "Charset": "GBK",
    "Variables": {
        "cookiepre": "ood9_2132_",
        "auth": "0f99xsrTxpWjj8KZJ4mmD1UqB0eqLHtFy9iRWuMdbM/yg46mi844T0VbvWGxyRZfHR/uGEZFDJ6GaIrMSECP",
        "saltkey": "qdkSCFNn",
        "member_uid": "1",
        "member_username": "admin",
        "member_avatar": "http://localhost/dz32/uc_server/avatar.php?uid=1&size=small",
        "groupid": "1",
        "formhash": "f1511567",
        "ismoderator": null,
        "readaccess": "200",
        "notice": {
            "newpush": "0",
            "newpm": "0",
            "newprompt": "0",
            "newmypost": "0"
        },
        "pageinfo": {
            "currPage": "1",
            "totalPage": "1",
            "totalRec": "8"
        },
        "result": [
            {
                "uid": "186101",
                "username": "定春",
                "gender": "1",    //性别：0=未设置, 1=男, 2=女（
                "distance": "4.63 KM"
            },
            {
                "uid": "35066",
                "username": "神乐",
                "gender": "2",
                "distance": "5.52 KM"
            }
        ]
    }
}
```
###Response【错误提示】
```json
{
    "error": "user_gender_not_set"  //用户性别未设置
}
```

Note
引用 plugin.php?id=ymb_api&module=get&lat={lat}&lon={lon}