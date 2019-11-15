> 本文持续收集 EH Forwarder Bot 2 及其各个组件所遇见的相关问题。内容持续更新中，欢迎投稿。

# EH Forwarder Bot 框架（EFB）相关问题
## Q: 发送消息后为什么收到了 `err_code: 1` 的错误提示？
从 Telegram 向从端发送消息后， 有时会收到如下错误提示：
```
Message is not sent.
ResponseError('err_code: 1; err_msg: ',)
```
在 EFB 中， 所有未知原因导致的错误都会返回 `err_code: 1`。遇到此类问题（事实上应该时遇到任何错误时）， 请提供相关错误日志方便开发者定位问题原因。 

# EFB Telegram 主端（ETM）相关问题
## Q：如何备份会话绑定（link）数据？
EFB 及其组件的所有数据都存储在 `EFB_DATA_PATH` 中，该路径默认是 `$HOME/.ehforwarderbot`。一般来说备份此文件夹就可以备份所有「配置档案」的相关数据。详细请参见[项目文档相关章节](https://ehforwarderbot.readthedocs.io/zh_CN/latest/directories.html)。

如要仅备份 ETM 的绑定数据的话，可以直接备份其中的数据库文件。默认位于 `$HOME/.ehforwarderbot/profiles/default/blueset.telegram/tgdata.db`，根据「配置档案」和运行实例 ID 的不同而会有所变化。该数据库里面保存了所有的会话绑定、消息历史、从端会话信息缓存等数据。

# EFB 微信从端（EWS）相关问题
## Q：为什么我无法登陆微信？
在启动 EWS 时，通常会提示用户扫描二维码，或通过手机确认登陆。如果出现类似以下的报错：
```
File "/user/lib/python3.7/site-packeges/itchat/components/hotreload.py"
     self.loginInfo['User'] = templates.User(self.loginInfo['User'])
KeyError: 'User'
```
则有可能时网页版微信被封禁。请在电脑端访问[网页版微信](https://web.wechat.com)确认自己网页版微信是否可以正常使用。详情可参考[关于微信网页版被禁止使用的调查报告（英语）](https://github.com/blueset/efb-wechat-slave/wiki/关于微信网页版被禁止使用的调查报告（英语）)。

# EFB QQ 从端（EQS）相关问题
> 转载自 [EQS 项目文档](https://github.com/milkice233/efb-qq-slave/blob/master/README_zh-CN.rst)，排版有做调整。

## Q：如何在主端（Telegram）撤回消息？
如果 QQ 客户端支持该操作，请编辑该消息并在该消息前段加上 <code>rm`</code> 字样即可在 QQ 端撤回该消息。同时请注意发出的消息仅能在发出后 2 分钟内撤回。

## Q：如何在主端（Telegram）编辑消息？
直接使用 Telegram 的编辑消息功能即可。

# EFB Facebook Messenger 从端（EFMS）相关问题
待完成。

# EFB 中间件相关问题
待完成。