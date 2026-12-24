# 墨鱼桌面版

阅读小说、观看视频，也能把常用网页放进小窗。这里提供 Mac 和 Windows 的程序、版本说明与更新清单。

## 下载 0.3.7

| 系统 | 下载 | 安装方式 |
| --- | --- | --- |
| Windows 10 / 11 x64 | [安装包](https://github.com/kiiiiiritoooo/moyu-releases/releases/download/v0.3.7/Moyu-0.3.7-Windows-x64-Setup.exe) | 选择安装文件夹。只选盘符会自动新建 `moyu` 文件夹。 |
| Windows 10 / 11 x64 | [便携版](https://github.com/kiiiiiritoooo/moyu-releases/releases/download/v0.3.7/Moyu-0.3.7-Windows-x64.zip) | 完整解压后打开 `Moyu.exe`，请保留同目录下的加载库。 |
| macOS 14 及以上 · Apple 芯片 | [Mac 版](https://github.com/kiiiiiritoooo/moyu-releases/releases/download/v0.3.7/Moyu-0.3.7-macOS-arm64.zip) | 解压后将「墨鱼」放入可写的应用程序目录再打开。 |

[发布记录](https://github.com/kiiiiiritoooo/moyu-releases/releases) · [本版 SHA-256 校验值](https://github.com/kiiiiiritoooo/moyu-releases/releases/download/v0.3.7/SHA256SUMS.txt)

Windows 使用电脑已有的 [Microsoft Edge WebView2](https://developer.microsoft.com/zh-cn/microsoft-edge/webview2/)。安装包未附带运行时。Windows 程序未做发布者签名，Mac 版使用临时签名，未经 Apple 公证。首次打开可能出现系统提示。

## 找书和找片

在首页搜索框左侧选「小说」或「视频」，输入作品名，按回车或点「搜索」。在同一作品下选择来源。点「平台」可以继续按应用名称查找，点「＋ 添加」可保存自己的网址。

- 输入书名或作者时可先看本地书目。提交搜索后，墨鱼会把关键词发给参与匹配的站点。勾选「含 Kazumi」可以同时查询本机规则中已适配的站点。
- 「去平台搜」会打开原站的搜索页。部分来源可能只有片段或试读，能否观看或阅读取决于原站的登录、地区和订阅要求。
- 打开章节后点「透明阅读」。视频开始播放后，点「选择播放样式」切换小窗。移入工具栏查看按钮说明。

## 以后怎么更新

从 0.3.6 或更早版本升级，请先退出墨鱼，手动安装一次。安装 0.3.7 后，墨鱼默认每天检查一次新版本，在「隐私与设置」里可以关闭、手动检查或跳过某个版本。只有确认「更新并重启」后才下载和替换程序，更新前请保存进度。

在线检查只请求版本清单。墨鱼会验证清单的 Ed25519 签名、包大小和 SHA-256。若需离线更新，把同一版本的 `stable.json` 和对应系统的 ZIP 放入同一文件夹，保留英文文件名，无需解压。进入「隐私与设置 → 本地更新…」选择清单即可。Windows 安装版也使用 Windows x64 的 ZIP 进行应用内升级。
