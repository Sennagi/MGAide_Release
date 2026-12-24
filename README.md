# MGAide

#### 毛怪助手 · Hanser 粉丝的专属综合工具箱

![Android](https://img.shields.io/badge/Android-11%2B-3DDC84?style=flat&logo=android&logoColor=white) ![Jetpack Compose](https://img.shields.io/badge/UI-Jetpack%20Compose-blue) ![Miuix](https://img.shields.io/badge/Miuix-0.9.3-4F6BED?style=flat) ![Media3](https://img.shields.io/badge/Media3-1.4.1-4F6BED?style=flat)

---

## 项目简介

MGAide、毛怪助手（原 毛怪的宝库）是面向 Hanser 粉丝（毛怪）的非官方综合工具箱，整合听歌、找图、资讯与同好交流于一体，基于 Jetpack Compose、Miuix 和 AndroidX Media3 构建。

- 音乐：常规曲库 / 线下 Live / 直播切片 / 素材在线收听，收录 Hanser 翻唱与原创曲目，支持歌词显示、下载
- 作品：设有图库、资源市场等功能板块汇集壁纸、表情包、粉丝二创作品
- 资讯：通过绑定账号实现在本程序内一键查看毛吧、B 站、抖音三平台动态
- 线下：独家毛怪雷达、名片交换，帮你记录你与其他毛怪的每次见面
- 生态：各平台原生打造，通过自有云服务将数据打通传递手表、平板、电脑

## 软件界面预览

### 主要界面

<img src="screenshot/main-audio.png" width="24%"> <img src="screenshot/main-tools.png" width="24%"> <img src="screenshot/main-dynamic.png" width="24%"> <img src="screenshot/main-mine.png" width="24%">

<img src="screenshot/mine-widgets.png" width="49%"> <img src="screenshot/mine-cards.png" width="49%">

### 播放界面

<img src="screenshot/player-cover.png" width="24%"> <img src="screenshot/player-lyrics.png" width="24%"> <img src="screenshot/player-comment.png" width="24%"> <img src="screenshot/player-card.png" width="24%">

<img src="screenshot/player-landscape-controls.png" width="49%"> <img src="screenshot/player-landscape.png" width="49%">

### 小镇合作板块界面

<img src="screenshot/town-wide.png" width="24%"> <img src="screenshot/town-trade.png" width="24%"> <img src="screenshot/town-manual.png" width="24%"> <img src="screenshot/town-more.png" width="24%">

### 特色界面

<img src="screenshot/feature.png" width="100%">

## 运行要求

- Android 11（API 30）或更高版本
- 背景模糊、液态玻璃等运行时视觉效果需要 Android 13+

## 下载与安装

- 从源码构建：`./gradlew :app:assembleDebug`，产物位于 `app/build/outputs/apk/debug/app-debug.apk`
- 应用内提供自更新，可在设置中检查并安装新版本

## 致谢

- [Miuix](https://github.com/compose-miuix-ui/miuix) - UI 组件与设计体系
- [AndroidX Media3](https://developer.android.com/media/media3) - 媒体播放与系统媒体会话
- [Melox](https://github.com/Sennagi/Melox) - 界面设计参考

