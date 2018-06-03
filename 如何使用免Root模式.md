### 声明
本软件还处于pre-alpha版，目前功能还不完善，界面需要改进。如果你觉得此软件不好，勿喷，提交你的代码来改进它。

使用中遇到问题请转至本页的Issues提交。

本教程按照最新版的软件编写，之后存在变更的可能。

右上角的Star点一下支持我咯

### 限制
经测试，通过Shizuku免Root控制组件开关仅在Android 8下生效。（低版本应需要自己编写服务，暂未去研究）

MIUI存在无法使用的可能性，若是小米用户出现问题请提Issue反馈。

仅能控制用户安装程序的组件，系统程序组件无法禁用。

### 准备工作
1. 下载安装Blocker

Play Store: https://play.google.com/store/apps/details?id=com.merxury.blocker

酷安: https://www.coolapk.com/apk/com.merxury.blocker

2. 下载安装Shizuku Manager

Play Store: https://play.google.com/store/apps/details?id=moe.shizuku.privileged.api

酷安: https://www.coolapk.com/apk/moe.shizuku.privileged.api

### 启用Shizuku控制器

1. 打开Blocker，划出侧边栏选择设置。设置界面选择通用，控制器模式(Controller Type)选择Shizuku。然后彻底关闭Blocker。

2. 打开Shizuku Manager, 按照屏幕提示方法启用Shizuku Manager.

3. Shizuku服务运行后，点击“已确认x个无需确认获取令牌的应用”卡片，在弹出的界面授予Blocker权限。

然后就可以开启Blocker，免Root控制应用程序组件了。enjoy

### TODO

1. 程序还很粗糙，未来需要改进。
2. 运行时获取Shizuku权限
3. Shizuku控制器改进，未能成功调用的时候增加提示
4. 编写自己的服务以适应低版本Android系统要求

