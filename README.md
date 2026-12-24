# MGAide

#### 毛怪助手 · Hanser 粉丝的专属综合工具箱

![Android](https://img.shields.io/badge/Android-11%2B-3DDC84?style=flat&logo=android&logoColor=white) ![Jetpack Compose](https://img.shields.io/badge/UI-Jetpack%20Compose-blue) ![Miuix](https://img.shields.io/badge/Miuix-0.9.3-4F6BED?style=flat) ![Media3](https://img.shields.io/badge/Media3-1.4.1-4F6BED?style=flat)

---

## 项目简介

MGAide、毛怪助手（原 毛怪的宝库）是面向 Hanser 粉丝（毛怪）的非官方综合工具箱，整合听歌、找图、资讯与同好交流于一体，基于 Jetpack Compose、Miuix 和 AndroidX Media3 构建。

- 音乐：曲库 / 直播 / 切片 / 素材在线收听，收录 Hanser 翻唱与原创曲目，支持歌词显示、下载、收藏、冷藏、播放列表
- 作品与资讯：图库、资源市场汇集壁纸、表情包与粉丝二创，活动情报与厦门攻略跟进线下动态
- 其他：手持弹幕、听歌记录与统计、桌面音乐小部件、云端同步、应用自更新

## 软件界面预览

### 首页与主要页面

| 首页 | 工具 | 动态 | 我的 |
|:---:|:---:|:---:|:---:|
| <img src="screenshot/main-audio.png" width="180"> | <img src="screenshot/main-tools.png" width="180"> | <img src="screenshot/main-dynamic.png" width="180"> | <img src="screenshot/main-mine.png" width="180"> |
| 问候语、近期上新与随机推荐，底部常驻迷你播放条 | 线下 / 作品 / 交流三大分组工具入口 | 关注动态与直播开播卡片 | 头像、UID 与收藏、听歌记录、打赏卡片 |

### 播放页面

| 封面页 | 歌词页 | 评论页 | 横屏播放 |
|:---:|:---:|:---:|:---:|
| <img src="screenshot/player-cover.png" width="180"> | <img src="screenshot/player-lyrics.png" width="180"> | <img src="screenshot/player-comment.png" width="180"> | <img src="screenshot/player-landscape.png" width="180"> |
| 大封面与播放控制，支持收藏、下载、计时与列表 | 逐行滚动的歌词，当前行高亮并带毛玻璃渐隐 | 歌曲评论与楼中楼回复，可点赞 | 横屏沉浸播放界面 |

| 玻璃卡片轮播 |
|:---:|
| <img src="screenshot/player-card.png" width="180"> |
| 横滑切换多种播放页样式（液态玻璃封面卡片） |

### 卡片与名片

| 首页卡片入口 | 交换记录 |
|:---:|:---:|
| <img src="screenshot/main-cards.png" width="180"> | <img src="screenshot/cards-history.png" width="180"> |
| 「我的」页的卡片式快捷入口，支持横滑 | 名片交换记录：时间、地点与交换对象 |

### 小镇助手与桌面组件

| 小镇助手首页 | 小镇助手横滑 | 小组件面板 |
|:---:|:---:|:---:|
| <img src="screenshot/town-home.png" width="180"> | <img src="screenshot/town-wide.png" width="180"> | <img src="screenshot/mine-widgets.png" width="180"> |
| 像素角色、憨币余额、坐标与监控点状态 | 同一页面的另一种横向展示，可左右滑动切换 | 「我的」页的小组件面板：听歌记录、名片交换、交换记录、我的打赏 |

## 运行要求

- Android 11（API 30）或更高版本
- 背景模糊、液态玻璃等运行时视觉效果需要 Android 13+

## 权限说明

- 扫码名片与卡面识别需要相机权限
- 名片交换、雷达与雷达聊天需要蓝牙与附近设备权限
- 厦门定位与雷达需要位置权限
- 手持弹幕需要悬浮窗权限
- 播放、直播监控与云同步需要通知与后台运行权限
- 应用自更新需要安装应用权限

## 下载与安装

- 从源码构建：`./gradlew :app:assembleDebug`，产物位于 `app/build/outputs/apk/debug/app-debug.apk`
- 应用内提供自更新，可在设置中检查并安装新版本

## 参与开发

开发前请阅读[工作区约定](AGENTS.md)和[源码地图](docs/architecture.md)。

## 致谢

- [Miuix](https://github.com/compose-miuix-ui/miuix) - UI 组件与设计体系
- [AndroidX Media3](https://developer.android.com/media/media3) - 媒体播放与系统媒体会话
- [Melox](https://github.com/Sennagi/Melox) - 界面设计参考

