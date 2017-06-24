# 说明
* 使用条件
1. 插件必须开启`动态交互`功能, 并设置好对应的端口
2. 使用相应版本的SDK(请自行下载), 使用前需引用SDK文件
* SDK说明
1. 使用前需执行```$CQ = new CoolQ();```//最新版本的SDK已默认执行此代码, 可忽略此步
2. 调用函数方法: $result = $CQ->functionName($pram,);
> 注释:

> 1. 除特殊说明，一般情况下函数均返回状态码(0为成功), 关于状态码的详细说明请见 [http://d.cqp.me/Pro/%E5%BC%80%E5%8F%91/Error](http://d.cqp.me/Pro/%E5%BC%80%E5%8F%91/Error)

> 2. 如果未注明函数参数是否可空，一律视为不可空

> 3. 如果没有列出参数信息，直接调用函数即可

# 函数列表

* 描述格式:
### [函数用途] `函数名(参数,,)` ---> 返回参数 [数据类型]
* 额外说明(可能没有)
> **参数名**(不区分大小写) `值类型` 参数说明

***

### [发送私聊信息] `sendPrivateMsg($QQ,$Msg)` ---> 状态码 [整数型(int)]
* **使用需赋予插件权限`[106]`**
* 可以发送给非好友用户，但是要先建立临时关系
> **QQ** `长整型(long)` 要接收消息的QQ号

> **Msg** `文本型(text)` 要发送的消息内容

### [发送群信息] `sendGroupMsg($Group,$Msg)` ---> 状态码 [整数型(int)]
* **使用需赋予插件权限`[101]`**
> **Group** `长整型(long)` 要接收消息的QQ群号

> **Msg** `文本型(text)` 要发送的消息内容

### [发送讨论组信息] `sendDiscussMsg($Discuss,$Msg)` ---> 状态码 [整数型(int)]
* **使用需赋予插件权限`[103]`**
> **Discuss** `长整型(long)` 要接收消息的讨论组号

> **Msg** `文本型(text)` 要发送的消息内容

### [赞他人名片] `sendLike($QQ,$Count=1)` ---> 状态码 [整数型(int)]
* **使用需赋予插件权限`[110]`**
* 使用手Q协议登录时，支持一次性赞1-10次，但当天第一次赞了对方不到10次，再次赞则不会增加次数;
* 使用平板协议登录时，只支持赞一次，如果选择赞10次，则不会赞对方。推测以上两个问题可能是因为酷Q自身协议还有部分小问题
> **QQ** `长整型(long)` 要赞名片的QQ

> **Count`(可空)`** `整数型(int)` 要赞的次数，最多10次，默认为1次

### [接收语音] `getRecord($FileName,$Format)` ---> 文件名 [文本型(text)]
* **使用需赋予插件权限`[30]`**
* 返回转换格式后的语音文件名(不带路径)
> **FileName** `文本型(text)` 语音文件名（不带路径）

> **Format** `文本型(text)` 所需的语音文件格式，目前支持 mp3,amr,wma,m4a,spx,ogg,wav,flac

### [取登录QQ] `getLoginQQ()` ---> 机器人QQ [长整型(long)]

### [置退出群] `setGroupLeave($Group,$Dissolution=false)` ---> 状态码 [整数型(int)]
* **使用需赋予插件`敏感`权限`[127]`**
* 当机器人为群主时，`Dissolution`不能为`false`，否则会失败
> **Group** `长整型(long)` 要退出/解散的群号

> **Dissolution`(可空)`** `逻辑型(bit)` 是否解散，真/解散 假/退出，默认为假

### [取Cookies] `getCookies()` ---> Cookies [文本型(text)]
* **使用需赋予插件`敏感`权限`[20]`**

### [取登录昵称] `getLoginNick()` ---> QQ昵称 [文本型(text)]

### [取CsrfToken] `getCsrfToken()` ---> CsrfToken [整数型(int)]
* **使用需赋予插件`敏感`权限`[20]`**

### [取群成员信息] `getGroupMemberInfo($Group,$QQ,$UseCache=true)` ---> 群成员信息数据 [[群成员信息(GroupMemberInfo)](#%E7%BE%A4%E6%88%90%E5%91%98%E4%BF%A1%E6%81%AF)]
* **使用需赋予插件权限`[130]`**
> **Group** `长整型(long)` 被查询的对象所在的群号

> **QQ** `长整型(long)` 被查询的对象QQ

> **UseCache`(可空)`** `逻辑型(bit)` 是否使用缓存，真/使用 假/不使用，默认为真

### [取陌生人信息] `getStrangerInfo($QQ,$UseCache=true)` ---> 陌生人信息数据 [[陌生人信息(StrangerInfo)](#%E9%99%8C%E7%94%9F%E4%BA%BA%E4%BF%A1%E6%81%AF)]
* **使用需赋予插件权限`[131]`**
> **QQ** `长整型(long)` 被查询的对象QQ

> **UseCache`(可空)`** `逻辑型(bit)` 使用缓存，真/使用 假/不使用，默认为真

### [字体转换] `getFontInfo($ID)` ---> 字体信息数据 [[字体信息(FontInfo)](#%E5%AD%97%E4%BD%93%E4%BF%A1%E6%81%AF)]
> **ID** `整数型(int)` 字体ID，即提交给接口的参数[font]

### [取匿名信息] `getAnonymousInfo($source)` ---> 匿名信息数据 [[匿名信息(AnonymousInfo)](#%E5%8C%BF%E5%90%8D%E4%BF%A1%E6%81%AF)]
> **source** `文本型(text)` 未转义的匿名信息，即提交给接口的参数[fromAnonymous]

### [取群文件信息] `getFileInfo($source)` ---> 文件信息数据 [[群文件信息(FileInfo)](#%E7%BE%A4%E6%96%87%E4%BB%B6%E4%BF%A1%E6%81%AF)]
> **source** `文本型(text)` 未转义的群文件信息，即提交给接口的参数[file]

### [置悬浮窗状态] `SetStatus($Data,$Unit,$Color)` ---> 数据文本[文本型(text)]
* 此函数的返回值无任何作用
> **Data** `文本型(text)` 要显示的数据文本，建议不要太长

> **Unit** `文本型(text)`数据单位，紧跟数据文本之后显示

> **Color** `整数型(int)` 悬浮窗显示的颜色，1/绿 2/橙 3/红 4/深红 5/黑 6/灰

### [置成员移除] `setGroupKick($Group,$QQ,$RefuseJoin=false)` ---> 状态码[整数型(int)]
* **使用需赋予插件权限`[120]`**
> **Group** `长整型(long)` 被操作的对象所在群号

> **QQ** `长整型(long)` 被操作对象的QQ号

> **RefuseJoin`(可空)`** `逻辑型(bit)` 不再接受加群申请，真/确认 假/取消，即允许再次加群，默认为假

### [置群员禁言] `setGroupBan($Group,$QQ,$Time=0)` ---> 状态码[整数型(int)]
* **使用需赋予插件权限`[121]`**
> **Group** `长整型(long)` 被操作的对象所在群号

> **QQ** `长整型(long)` 被操作对象的QQ号

> **Time`(可空)`** `整数型(int)` 禁言时间（单位：秒），0为解除禁言，默认为0

### [置群管理员] `setGroupAdmin($Group,$QQ,$Become=false)` ---> 状态码[整数型(int)]
* **使用需赋予插件权限`[122]`**
> **Group** `长整型(long)` 被操作的对象所在群号

> **QQ** `长整型(long)` 被操作对象的QQ号

> **Become`(可空)`** `逻辑型(bit)` 设置被操作对象为管理员，真/设置 假/取消，默认为假

### [置全群禁言] `setGroupWholeBan($Group,$IsGag=false)` ---> 状态码[整数型(int)]
* **使用需赋予插件权限`[123]`**
> **Group** `长整型(long)` 被操作的群

> **IsGag`(可空)`** `逻辑型(bit)` 设置全群禁言开关，真/开启 假/关闭，默认为假

### [置群匿名设置] `setGroupAnonymous($Group,$Open=false)` ---> 状态码[整数型(int)]
* **使用需赋予插件权限`[125]`**
> **Group** `长整型(long)` 被操作的群

> **Open`(可空)`** `逻辑型(bit)` 设置群匿名开关，真/开启 假/关闭，默认为假

### [置群成员名片] `setGroupCard($Group,$QQ,$Card=null)` ---> 状态码[整数型(int)]
* **使用需赋予插件权限`[126]`**
> **Group** `长整型(long)` 被操作的对象所在群号

> **QQ** `长整型(long)` 被操作对象的QQ号

> **Card`(可空)`** `文本型(text)` 新名片，参数为空时为删除群名片，默认为空

### [置讨论组退出] `setDiscussLeave($Discuss)` ---> 状态码[整数型(int)]
* **使用需赋予插件权限`[140]`**
> **Group** `长整型(long)` 要退出的讨论组号

### [置群添加请求] `setGroupAddRequest($responseFlag,$subtype,$type,$Msg=null)` ---> 状态码[整数型(int)]
* **使用需赋予插件权限`[151]`**
> **responseFlag** `文本型(text)	` 反馈标识,即提交给接口的参数[responseFlag]

> **subtype** `整数型(int)` 处理类型，1/群添加 2/群邀请

> **type** `整数型(int)` 处理结果，1/通过 2/拒绝

> **Msg`(可空)`** `文本型(text)` 理由，仅拒绝时有效

### [置匿名成员禁言] `setGroupAnonymousBan($Group,$Anonymous,$Time=0)` ---> 状态码[整数型(int)]
* **使用需赋予插件权限`[124]`**
> **Group** `长整型(long)` 被操作对象所在的群号

> **Anonymous** `文本型(text)` 未转义的匿名信息，即提交给接口的参数[fromAnonymous]

> **Time`(可空)`** `整数型(int)` 禁言时间（单位:秒），不支持解禁

### [置好友添加请求] `setFriendAddRequest($responseFlag,$Type,$Name=null)` ---> 状态码[整数型(int)]
* **使用需赋予插件权限`[150]`**
> **responseFlag** `文本型(text)	` 处理标识，即提交给接口的参数[responseFlag]

> **Type** `整数型(int)` 处理结果，1/通过 2/拒绝

> **Name`(可空)`** `文本型(text)` 备注，仅通过时有效，默认为空

### [置群成员专属头衔] `setGroupSpecialTitle($Group,$QQ,$Tip=null,$Time=0)` ---> 状态码[整数型(int)]
* **使用需赋予插件权限`[128]`**
* 需群主权限
> **Group** `长整型(long)` 被操作对象所在的群号

> **QQ** `长整型(long)` 被操作对象的QQ号

> **Tip`(可空)`** `文本型(text)` 要设置的专属头衔，参数值为空时将删除头衔，默认为空

> **Time`(可空)`** `整数型(int)` 专属头衔有效期（单位为秒），如果永久有效，这里填写-1

### [下载文件] `downFile($URL,$Name=null,$Type=1,$MD5=null)` ---> 文件相对路径 [文本型(text)]
> **URL** `文本型(text)` 文件的网络地址

> **Name`(可空)`** `文本型(text)` 下载后保存的文件名（含文件格式名），如果未传入参数值,将使用md5值

> **Type`(可空)`** `整数型(int)` 文件类型，1/图片 2/语音，默认为1

> **MD5`(可空)`** `文本型(text)` 完整文件的MD5校验码，如果未传入参数值，将不检验文件

### [获取图片信息] `getImageInfo($FileName)` ---> 图片信息数据 [[图片信息(ImageInfo)](#%E5%9B%BE%E7%89%87%E4%BF%A1%E6%81%AF)]
> **File** `文本型(text)` 图片名（不带路径），并且必须是酷Q收到的图片

### [取群成员列表] `getGroupMemberList($GroupID)` ---> 群成员信息数据数组 [[群成员信息(GroupMemberInfo)](#%E7%BE%A4%E6%88%90%E5%91%98%E4%BF%A1%E6%81%AF)]
* **使用需赋予插件权限`[160]`**
> **GroupID** `长整型(long)` 需要获取群成员的群号

### [取群列表] `getGroupList()` ---> 群列表信息数据数组 [[群列表信息(GroupListInfo)](#%E7%BE%A4%E5%88%97%E8%A1%A8%E4%BF%A1%E6%81%AF)]
* **使用需赋予插件权限`[161]`**

### [取AuthCode] `getAuthCode()` ---> AuthCode [整数型(int)]

# 数据类型

## 群成员信息
> `GroupMemberInfo`
* **Group** `长整型(int64)` 群号
* **QQ** `长整型(long)` QQ号
* **Name** `文本型(text)` QQ昵称
* **Card** `文本型(text)` 群名片
* **Gender** `整数型(int)` 性别,0/男性 1/女性
* **Old** `整数型(int)` 年龄
* **City** `文本型(text)` 地区或城市
* **JoinTime** `整数型(int)` 加群时间(时间戳)
* **LastTime** `整数型(int)` 最后发言时间(时间戳)
* **Power** `整数型(int)` 管理权限,1/成员 2/管理员 3/群主
* **Tip** `文本型(text)` 专属头衔
* **Level** `文本型(text)` 成员所处等级名称
* **InBlackList** `整数型(int)` 是否为不良记录成员,0/不是 1/是
* **AllowChangeCard** `整数型(int)` 允许修改名片,0/不允许 1/允许
* **TipExpireTime** `整数型(int)` 专属头衔过期时间(时间戳)

## 陌生人信息
> `StrangerInfo`
* **QQ** `长整型(long)` QQ号
* **Name** `文本型(text)` QQ昵称
* **Gender** `整数型(int)` 性别,0/男性 1/女性 255/未知
* **Old** `整数型(int)` 年龄

## 字体信息
> `FontInfo`
* **Name** `文本型(text)` 字体名称
* **Number** `整数型(int)` 字体字号
* **Color** `整数型(int)` 字体颜色
* **Style** `整数型(int)` 字体样式,粗体：1 斜体：2 下划线：4
* **Bubble** `整数型(int)` 气泡

## 匿名信息
> `AnonymousInfo`
* **AID** `长整型(long)` 匿名用户的标识
* **Code** `文本型(text)` 匿名用户的代号,如"大力鬼王"
* **Token** `文本型(text)` 匿名用户的Token

## 群文件信息
> `FileInfo`
* **Size** `长整型(long)` 文件大小,单位B
* **Busid** `整数型(int)` 文件的Busid
* **Name** `文本型(text)` 文件名
* **ID** `文本型(text)` 文件ID

## 图片信息
> `ImageInfo`
* **md5** `文本型(text)` 图片文件的md5值
* **width** `整数型(int)` 图片宽度
* **height** `整数型(int)` 图片高度
* **size** `整数型(int)` 图片文件大小,单位b
* **url** `文本型(text)` 图片的网络下载地址
* **addtime** `整数型(int)` 图片上传至腾讯服务器的时间

## 群列表信息
> `GroupListInfo`
* **Group** `长整型(long)` 群号
* **Name** `文本型(text)` 群名称