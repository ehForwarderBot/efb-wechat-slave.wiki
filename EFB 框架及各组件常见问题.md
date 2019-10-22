> 本文持续收集 EH Forwarder Bot 2 及其各个组件所遇见的相关问题。内容持续更新中，欢迎投稿。

# EH Forwarder Bot 框架（EFB）相关问题
待完成。

# EFB Telegram 主端（ETM）相关问题
## Q：如何备份会话绑定（link）数据？
EFB 及其组件的所有数据都存储在 `EFB_DATA_PATH` 中，该路径默认是 `$HOME/.ehforwarderbot`。一般来说备份此文件夹就可以备份所有「配置档案」的相关数据。详细请参见[项目文档相关章节](https://ehforwarderbot.readthedocs.io/zh_CN/latest/directories.html)。

如要仅备份 ETM 的绑定数据的话，可以直接备份其中的数据库文件。默认位于 `$HOME/.ehforwarderbot/profiles/default/blueset.telegram/tgdata.db`，根据「配置档案」和运行实例 ID 的不同而会有所变化。该数据库里面保存了所有的会话绑定、消息历史、从端会话信息缓存等数据。

# EFB 微信从端（EWS）相关问题
待完成。

# EFB QQ 从端（EQS）相关问题
待完成。

# EFB Facebook Messenger 从端（EFMS）相关问题
待完成。

# EFB 中间件相关问题
待完成。