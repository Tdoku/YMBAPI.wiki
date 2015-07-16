###用户头像URL地址：
* 小：uc_server/data/avatar/000/{a}/{b}/{c}_avatar_small.jpg
* 中：uc_server/data/avatar/000/{a}/{b}/{c}_avatar_middle.jpg
* 大：uc_server/data/avatar/000/{a}/{b}/{c}_avatar_big.jpg

a,b,c的值由用户uid确定
将uid左侧填充0至6位数后分成3组两位数

如：
uid＝8的用户 ＝> uid = 000008 =>头像路径：uc_server/data/avatar/000/00/00/08_avatar_big.jpg

uid＝123456的用户 ＝> uid = 123456 =>头像路径：uc_server/data/avatar/000/12/34/56_avatar_big.jpg

**短期内uid不会有6位以上的