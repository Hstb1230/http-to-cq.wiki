# 说明
* 使用条件
1. 插件必须开启`动态交互`功能, 并设置好对应的端口
2. 使用相应版本的SDK(请自行下载), 使用前需引用SDK文件
* SDK说明
1. 使用前需执行```$CQ = new CoolQ();```//最新版本的SDK已默认执行此代码, 可忽略此步
2. 调用函数方法: $result = $CQ->functionName($pram,);

# 函数列表

> 说明:

* 若无注明，调用函数后只返回状态码(`0`为成功), 关于状态码的详细说明请见 [http://d.cqp.me/Pro/开发/Error](http://d.cqp.me/Pro/%E5%BC%80%E5%8F%91/Error)

* 描述格式:
### [函数用途] `函数名(参数名,,)` ---> 返回参数 [数据类型]
* 额外说明(可能没有)

参数名|值类型|默认值|可选值|参数说明
-|-|-|-|-

> 如果存在`默认值`, 则该参数可为空

***

### [发送私聊信息] `sendPrivateMsg($QQ,$Msg)` ---> 状态码 [int]
* **使用需赋予插件权限`[106]`**
* 可以发送给非好友用户，但是要先建立临时关系

参数名|值类型|参数说明
-|-|-
`QQ`|long| 要接收消息的QQ号
`Msg`|string| 要发送的消息内容

### [发送群信息] `sendGroupMsg($Group,$Msg)` ---> 状态码 [int]
* **使用需赋予插件权限`[101]`**

参数名|值类型|参数说明
-|-|-
`Group`|long| 要接收消息的QQ群号
`Msg`|string| 要发送的消息内容

### [发送讨论组信息] `sendDiscussMsg($Discuss,$Msg)` ---> 状态码 [int]
* **使用需赋予插件权限`[103]`**

参数名|值类型|参数说明
-|-|-
`Discuss`|long| 要接收消息的讨论组号
`Msg`|string| 要发送的消息内容

### [赞他人名片] `sendLike($QQ,$Count=1)` ---> 状态码 [int]
* **使用需赋予插件权限`[110]`**
* 使用手Q协议登录时，支持一次性赞1-10次，但当天第一次赞了对方不到10次，再次赞则不会增加次数;
* 使用平板协议登录时，只支持赞一次，如果选择赞10次，则不会赞对方。推测以上两个问题可能是因为酷Q自身协议还有部分小问题

参数名|值类型|默认值|可选值|参数说明
-|-|-|-|-
`QQ`|long||| 要赞名片的QQ
`Count`|int|`1`|`2`-`10`| 要赞的次数，最多为`10`次

### [接收语音] `getRecord($FileName,$Format)` ---> 文件名 [string]
* **使用需赋予插件权限`[30]`**
* 返回转换格式后的语音文件名(不带路径)

参数名|值类型|可选值|参数说明
-|-|-|-
`FileName`|string|| 语音文件名（不带路径）
`Format`|string|`mp3`/`amr`/`wma`/`m4a`/`spx`/`ogg`/`wav`/`flac`| 所需的语音文件格式

### [取登录QQ] `getLoginQQ()` ---> 机器人QQ [long]

### [置退出群] `setGroupLeave($Group,$Dissolution=false)` ---> 状态码 [int]
* **使用需赋予插件`敏感`权限`[127]`**
* 当机器人为群主时，`Dissolution`不能为`false`，否则会失败

参数名|值类型|默认值|可选值|参数说明
-|-|-|-|-
`Group`|long||| 要`退出/解散`的群号
`Dissolution`|boolean|`true`|`false`| `解散/不解散`该群, `false`为`不解散`, `true`为`解散`

### [取Cookies] `getCookies()` ---> Cookies [string]
* **使用需赋予插件`敏感`权限`[20]`**

### [取登录昵称] `getLoginNick()` ---> QQ昵称 [string]

### [取CsrfToken] `getCsrfToken()` ---> CsrfToken [int]
* **使用需赋予插件`敏感`权限`[20]`**

### [取群成员信息] `getGroupMemberInfo($Group,$QQ,$UseCache=true)` ---> 群成员信息数据 [[群成员信息(GroupMemberInfo)](#%E7%BE%A4%E6%88%90%E5%91%98%E4%BF%A1%E6%81%AF)]
* **使用需赋予插件权限`[130]`**

参数名|值类型|默认值|可选值|参数说明
-|-|-|-|-
`Group`|long||| 被查询的对象所在的群的号码
`QQ`|long||| 被查询的对象的QQ号码
`UseCache`|boolean|`true`|`false`| `使用/不使用`缓存, `true`为`使用`, `false`为`不使用`

### [取陌生人信息] `getStrangerInfo($QQ,$UseCache=true)` ---> 陌生人信息数据 [[陌生人信息(StrangerInfo)](#%E9%99%8C%E7%94%9F%E4%BA%BA%E4%BF%A1%E6%81%AF)]
* **使用需赋予插件权限`[131]`**

参数名|值类型|默认值|可选值|参数说明
-|-|-|-|-
`QQ`|long||| 被查询的对象QQ
`UseCache`|boolean|`true`|`false`| `使用/不使用`缓存, `true`为`使用`, `false`为`不使用`

### [字体转换] `getFontInfo($ID)` ---> 字体信息数据 [[字体信息(FontInfo)](#%E5%AD%97%E4%BD%93%E4%BF%A1%E6%81%AF)]
参数名|值类型|参数说明
-|-|-
`ID`|int| 字体ID，即提交给接口的参数`font`

### [取匿名信息] `getAnonymousInfo($source)` ---> 匿名信息数据 [[匿名信息(AnonymousInfo)](#%E5%8C%BF%E5%90%8D%E4%BF%A1%E6%81%AF)]
参数名|值类型|参数说明
-|-|-
`source`|string| 未转义的匿名信息，即提交给接口的参数`fromAnonymous`

### [取群文件信息] `getFileInfo($source)` ---> 文件信息数据 [[群文件信息(FileInfo)](#%E7%BE%A4%E6%96%87%E4%BB%B6%E4%BF%A1%E6%81%AF)]
参数名|值类型|参数说明
-|-|-
`source`|string| 未转义的群文件信息，即提交给接口的参数`file`

### [置悬浮窗状态] `SetStatus($Data,$Unit,$Color)` ---> 数据文本[string]
* 此函数的返回值无任何作用

参数名|值类型|可选值|参数说明
-|-|-|-
`Data`|string|| 要显示的数据文本, 建议不要太长
`Unit`|string|| 数据单位, 紧跟数据文本之后显示
`Color`|int|`1`-`6`| 悬浮窗显示的颜色, `1`为`绿`, `2`为`橙`, `3`为`红`, `4`为`深红`, `5`为`黑`, `6`为`灰`

### [置成员移除] `setGroupKick($Group,$QQ,$RefuseJoin=false)` ---> 状态码[int]
* **使用需赋予插件权限`[120]`**

参数名|值类型|默认值|可选值|参数说明
-|-|-|-|-
`Group`|long||| 被操作的对象所在群号
`QQ`|long||| 被操作对象的QQ号
`RefuseJoin`|boolean|`false`|`true`| `拒绝/不拒绝`再加群, `false`为`不拒绝`, `true`为`拒绝`

### [置群员禁言] `setGroupBan($Group,$QQ,$Time=0)` ---> 状态码[int]
* **使用需赋予插件权限`[121]`**

参数名|值类型|默认值|参数说明
-|-|-|-
`Group`|long|| 被操作的对象所在群号
`QQ`|long|| 被操作对象的QQ号
`Time`|int|`0`| 禁言时间，单位:秒，`0`为`解禁`

### [置群管理员] `setGroupAdmin($Group,$QQ,$Become=false)` ---> 状态码[int]
* **使用需赋予插件权限`[122]`**

参数名|值类型|默认值|可选值|参数说明
-|-|-|-|-
`Group`|long||| 被操作的对象所在群号
`QQ`|long||| 被操作对象的QQ号
`Become`|boolean|`false`|`true`| `取消/设置`管理员, `false`为`取消`, `true`为`设置`

### [置全群禁言] `setGroupWholeBan($Group,$IsGag=false)` ---> 状态码[int]
* **使用需赋予插件权限`[123]`**

参数名|值类型|默认值|可选值|参数说明
-|-|-|-|-
`Group`|long||| `开启/关闭`全群禁言的群
`IsGag`|boolean|`false`|`true`| `开启/关闭`全群禁言, `false`为`关闭`, `true`为`开启`

### [置群匿名设置] `setGroupAnonymous($Group,$Open=false)` ---> 状态码[int]
* **使用需赋予插件权限`[125]`**

参数名|值类型|默认值|可选值|参数说明
-|-|-|-|-
`Group`|long||| `开启/关闭`群匿名功能的群
`Open`|boolean|`false`|`true`| `开启/关闭`群匿名功能，`true`为`开启`,  `false`为`关闭`

### [置群成员名片] `setGroupCard($Group,$QQ,$Card=null)` ---> 状态码[int]
* **使用需赋予插件权限`[126]`**

参数名|值类型|默认值|参数说明
-|-|-|-
`Group`|long|| 被操作的对象所在群号
`QQ`|long|| 被操作对象的QQ号
`Card`|string|`null`| 新名片，`null`为`删除群名片`

### [置讨论组退出] `setDiscussLeave($Discuss)` ---> 状态码[int]
* **使用需赋予插件权限`[140]`**

参数名|值类型|参数说明
-|-|-
`Group`|long| 要退出的讨论组号

### [置群添加请求] `setGroupAddRequest($responseFlag,$subtype,$type,$Msg=null)` ---> 状态码[int]
* **使用需赋予插件权限`[151]`**

参数名|值类型|默认值|可选值|参数说明
-|-|-|-|-
`responseFlag`|string||| 反馈标识, 即提交给接口的参数`responseFlag`
`subtype`|int`||`1`/`2`| 处理类型, `1`为`群添加`, `2`为`群邀请`
`type`|int||`1`/`2`| `通过/拒绝`请求, `1`为`通过`, `2`为`拒绝`
`Msg`|string|`null`|| 拒绝理由，仅拒绝时有效

### [置匿名成员禁言] `setGroupAnonymousBan($Group,$Anonymous,$Time=0)` ---> 状态码[int]
* **使用需赋予插件权限`[124]`**

参数名|值类型|参数说明
-|-|-
`Group`|long| 被操作对象所在的群号
`Anonymous`|string| 未转义的匿名信息，即提交给接口的参数`fromAnonymous`
`Time`|int| 禁言时间(单位:秒)，不支持解禁

### [置好友添加请求] `setFriendAddRequest($responseFlag,$Type,$Name=null)` ---> 状态码[int]
* **使用需赋予插件权限`[150]`**

参数名|值类型|默认值|可选值|参数说明
-|-|-|-|-
`responseFlag`|string||| 处理标识，即提交给接口的参数`responseFlag`
`Type`|int||`1`/`2`| `通过/拒绝`请求，`1`为`通过`，`2`为`拒绝`
`Name`|string|`null`|| 备注，仅通过时有效

### [置群成员专属头衔] `setGroupSpecialTitle($Group,$QQ,$Tip=null,$Time=0)` ---> 状态码[int]
* **使用需赋予插件权限`[128]`**
* 需群主权限

参数名|值类型|默认值|参数说明
-|-|-|-
`Group`|long|| 被操作对象所在的群号
`QQ`|long|| 被操作对象的QQ号
`Tip`|string|`null`| 要设置的专属头衔，`null`为`删除头衔`
`Time`|int|| 专属头衔有效期(单位为秒)，`-1`为`永久有效`

### [下载文件] `downFile($URL,$Name=null,$Type=1,$MD5=null)` ---> 文件相对路径 [string]

参数名|值类型|默认值|可选值|参数说明
-|-|-|-|-
`URL`|string||| 文件的网络地址
`Name`|string|`md5值`|| 下载后保存的文件名（含文件格式名），未传入值时使用文件md5值
`Type`|int|`1`|`2`| 文件类型，`1`为`图片`，`2`为`语音`
`MD5`|string||| 完整文件的MD5校验码，未传入参数值时不检验文件完整性

### [获取图片信息] `getImageInfo($FileName)` ---> 图片信息数据 [[图片信息(ImageInfo)](#%E5%9B%BE%E7%89%87%E4%BF%A1%E6%81%AF)]
参数名|值类型|参数说明
-|-|-
`File`|string| 图片名(不带路径)，并且必须是酷Q收到的图片(即CQ码中的值)

### [取群成员列表] `getGroupMemberList($GroupID)` ---> 群成员信息数据数组 [[群成员信息(GroupMemberInfo)](#%E7%BE%A4%E6%88%90%E5%91%98%E4%BF%A1%E6%81%AF)]
* **使用需赋予插件权限`[160]`**

参数名|值类型|参数说明
-|-|-
`GroupID`|long| 需要获取群成员的群号

### [取群列表] `getGroupList()` ---> 群列表信息数据数组 [[群列表信息(GroupListInfo)](#%E7%BE%A4%E5%88%97%E8%A1%A8%E4%BF%A1%E6%81%AF)]
* **使用需赋予插件权限`[161]`**

### [取AuthCode] `getAuthCode()` ---> AuthCode [int]

# 数据类型

## 群成员信息
> `GroupMemberInfo`

成员名|类型|说明
-|-|-
`Group`|long| 群号
`QQ`|long| QQ号
`Name`|string| QQ昵称
`Card`|string| 群名片
`Gender`|int| 性别，`0`为`男`，`1`为`女`
`Old`|int| 年龄
`City`|string| 地区或城市
`JoinTime`|int| 加群时间(时间戳)
`LastTime`|int| 最后发言时间(时间戳)
`Power`|int| 管理权限，`1`为`成员`，`2`为`管理员`，`3`为`群主`
`Tip`|string| 专属头衔
`Level`|string| 成员所处等级名称
`InBlackList`|int| `是/不是`不良记录成员，`0`为`不是`，`1`为`是`
`AllowChangeCard`|int| `允许/不允许`修改名片，`0`为`不允许`，`1`为`允许`
`TipExpireTime`|int| 专属头衔过期时间(时间戳)

## 陌生人信息
> `StrangerInfo`

成员名|类型|说明
-|-|-
`QQ`|long| QQ号
`Name`|string| QQ昵称
`Gender`|int| 性别，`0`为`男`，`1`为`女`，`255`为`未知`
`Old`|int| 年龄

## 字体信息
> `FontInfo`

成员名|类型|说明
-|-|-
`Name`|string| 字体名称
`Number`|int| 字体字号
`Color`|int| 字体颜色
`Style`|int| 字体样式，`1`为`粗体`，`2`为`斜体`，`4`为`下划线`
`Bubble`|int| 气泡

## 匿名信息
> `AnonymousInfo`

成员名|类型|说明
-|-|-
`AID`|long| 匿名用户的标识
`Code`|string| 匿名用户的代号，如`大力鬼王`
`Token`|string| 匿名用户的`Token`，可用于`禁言`操作

## 群文件信息
> `FileInfo`

成员名|类型|说明
-|-|-
`Size`|long| 文件大小，单位：`B`
`Busid`|int| 文件的Busid
`Name`|string| 文件名
`ID`|string| 文件ID

## 图片信息
> `ImageInfo`

成员名|类型|说明
-|-|-
`md5`|string| 图片文件的`md5值`
`width`|int| 图片宽度
`height`|int| 图片高度
`size`|int| 图片文件大小,单位:`B`
`url`|string| 图片的网络下载地址
`addtime`|int| 图片上传至腾讯服务器的时间

## 群列表信息
> `GroupListInfo`

成员名|类型|说明
-|-|-
`Group`|long| 群号
`Name`|string| 群名称