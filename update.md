#版本更新
## index.php

###Request请求参数（Method：POST）
```php
module string update （必填）

platform string ios/android （必填）
version int 100 （必填）(代表1.0.0 依次类推)
```
###Response
```json
{
    "version":"100",    // 新版本的版本号
    "url":""    // 新版本的完整地址，如果没有则为空
}
```