# Flymby Android TV

Flymby 是一款面向 Android TV 和 Google TV 的媒体客户端。用电视遥控器即可浏览家庭媒体库、播放网盘和 U 盘视频，或观看 IPTV 直播。

## 下载

可在 [GitHub Releases](https://github.com/fbinba3955/flymby-android-tv/releases/latest) 下载最新正式版安装包（当前版本 `v0.6.10`）。

电视或电视盒子需运行 Android 8.0 或更高版本，并使用 ARM 系统。按设备系统支持的架构选择安装包：

| APK | 适用设备 |
| --- | --- |
| `universal` | 同时包含 32 位和 64 位 ARM 支持。不确定设备架构时选这个包。 |
| `arm64-v8a` | 支持 64 位 ARM 应用的设备。 |
| `armeabi-v7a` | 运行 32 位 ARM 系统的设备。 |

## 主要功能

- **影视媒体库**可连接 Emby、Jellyfin、飞牛影视、原生飞牛与 Fly 云助手。支持多服务切换、首页精选、媒体库浏览、搜索、收藏、季集选择和断点续播。详情页可展示多平台评分和热门短评。
- **网盘和 WebDAV**支持浏览文件夹、播放视频和继续观看。阿里云盘、百度网盘、115 网盘、123 云盘、移动云盘、天翼云盘、夸克网盘和光鸭云盘可在电视上扫码登录。华为云空间和 UC 网盘可用四位码导入，WebDAV 可手动添加。
- **IPTV 直播**可添加在线或本地的 M3U、M3U8、TXT 直播源，按分组浏览和收藏频道，查看 EPG 节目单，并在播放时切换频道。
- **播放器**支持按片源选择画质、媒体版本、音轨和字幕，也支持倍速、画面比例调整、弹幕、自动连播和按标记跳过片头片尾。
- **本地与 U 盘视频**可用内置文件浏览器打开。入口在「设置 → 备份与恢复 → 浏览本地/USB文件」。
- **手机遥控**支持鸿蒙版 Flymby 在同一局域网内扫码配对，用手机操作方向键、播放进度和音量，也能在电视输入框中直接打字。
- **配置迁移**支持从鸿蒙版 Flymby 通过四位码同步服务配置，也可导入兼容的本地 JSON 备份。

## 安装与使用

1. 从 Releases 下载适合设备的 `.apk` 文件，并通过 U 盘或文件传输工具复制到电视。
2. 在电视上用文件管理器打开 APK。系统提示时，允许该文件管理器安装未知应用。
3. 打开 Flymby，在「服务」中添加媒体服务器或 IPTV 直播源，也可从「网盘」连接网盘或 WebDAV。

## 界面截图

### 首页

![Flymby Android TV 首页](screenshots/home.jpg)

### 影片详情

![Flymby Android TV 影片详情页](screenshots/detail.jpg)

### 播放设置

![Flymby Android TV 播放设置页](screenshots/playback-settings.jpg)

## 问题反馈

欢迎加入 QQ 群 **442125481** 交流使用体验和反馈问题。

请在 [GitHub Issues](https://github.com/fbinba3955/flymby-android-tv/issues) 附上电视或盒子的型号、系统版本、Flymby 版本和复现步骤。提交截图或日志前，请遮盖服务器地址、账号和访问令牌。
