---
layout: app
app_id: man_yue
title: 漫阅+：本地漫画、离线阅读与 NAS 书库
description: 了解漫阅+ 的本地漫画导入、离线阅读、WebDAV、SMB 与服务器书库支持，按自己的文件和阅读场景开始使用。
permalink: /apps/manyue/
modified: 2026-12-01
---

漫阅+ 是一款用于 **iPhone 与 iPad 的漫画阅读器和个人书库管理工具**。可以阅读自己导入的漫画文件，添加漫画源，或连接个人 NAS 与漫画服务器。中国区商店名称是「漫阅+ 漫画阅读器」。

**漫画文件和漫画源由用户自行添加。** 漫阅提供阅读与整理工具，内容取决于你使用的文件、来源和服务器。

## 先按自己的书库选择入口

| 你的内容在哪里 | 适合的方式 |
| --- | --- |
| iPhone / iPad 的「文件」App | [导入本地漫画]({{ '/guides/manyue-getting-started/' | relative_url }})，支持 CBZ、CBR、CB7、ZIP、RAR、7z、PDF 等格式 |
| 已经导入或下载到设备 | 出发前[检查离线阅读]({{ '/guides/manyue-offline-preflight/' | relative_url }})是否完整可用 |
| 自己的 NAS 或网盘 | 按服务类型阅读 [WebDAV]({{ '/guides/manyue-webdav-library/' | relative_url }}) 或 [SMB]({{ '/guides/manyue-smb-library/' | relative_url }}) 连接教程 |
| 已部署的漫画服务器 | 从 [Komga]({{ '/guides/manyue-komga-library/' | relative_url }}) 或 [Kavita]({{ '/guides/manyue-kavita-library/' | relative_url }}) 开始，也支持 Suwayomi / Tachidesk、LANraragi 等书库 |
| 自己选择的漫画源 | [导入自备漫画源]({{ '/guides/manyue-source-import/' | relative_url }})，使用 JS / .ManYue 文件或源链接 |

第一次使用，建议从一个自己拥有或有权阅读的本地文件开始：[漫阅入门：导入本地漫画并离线阅读]({{ '/guides/manyue-getting-started/' | relative_url }})。

## 阅读与整理

漫阅提供单页与双页布局、横竖屏阅读、图片缩放和浅色 / 深色主题。可以使用书架分组、阅读历史、书签与待阅读列表整理内容，从上次位置继续阅读。

通过 iCloud 或 WebDAV，可以同步阅读历史、收藏和应用设置。这里的同步范围不等于把所有漫画文件都上传到另一台设备；需要离线阅读的内容，应确认已经导入或下载到当前设备。

## NAS、服务器与会员边界

商店说明将 iCloud / WebDAV 同步、云存储导入、SMB 服务等列为 Pro 权益；服务器书库、图片增强、批量操作等列为 Ultra 权益。实际权益与价格以 App 内购买页和所在地区商店为准。

OPDS-PSE 支持逐页阅读。普通 OPDS 条目如果只提供整包下载链接，不能直接逐页阅读。连接前需要确认服务器实际提供的接口类型，而不是仅看到「支持 OPDS」就认为所有阅读方式相同。

## 常见问题

### 漫阅里自带漫画吗？

不提供漫画内容。用户自行添加漫画文件、漫画源或个人服务器，来源的内容与可用性各不相同。

### 可以离线阅读吗？

已导入或已下载到设备的内容可以离线阅读。远程书库里的项目仅出现在列表中，并不代表文件已经保存在本机。

### 可以读 CBZ、CBR 和 PDF 吗？

公开说明支持这些常见格式，也列有 CB7、ZIP、RAR 与 7z。具体文件是否能读取还受压缩方式、文件完整性及内容影响，不宜理解为所有加密或特殊压缩包都兼容。

### 可以连接 Komga 或 Kavita 吗？

可以，公开说明列出 Komga、Kavita、Suwayomi / Tachidesk、LANraragi 和 OPDS / Ubooquity 等服务器书库。需要自己准备可访问的服务器与相应账号，部分能力属于 Ultra 权益。

## 版本与来源

2026 年 12 月 1 日核对：[中国区 Apple 公开查询](https://itunes.apple.com/lookup?id=6753895889&country=cn&entity=software)列出 **2.0.8**，最低要求 iOS / iPadOS 15.0。该版本的公开发行说明与下方记录的 2.0.7 相同；本次未据此推断额外功能或操作入口，也未进行真机验收。


2026 年 11 月 24 日核对：[中国区公开查询](https://itunes.apple.com/lookup?id=6753895889&country=cn&entity=software)列出 **2.0.7**，最低 iOS / iPadOS 15.0。发行说明称漫画封面下载默认保存到系统相册，改进 iPad 返回操作、设置开关与内置网页交互，并支持从「文件」App 打开并导入 `.js` 漫画源文件。以上为公开发行说明，具体权限与设备表现以实际界面为准；本次未进行真机验收。

2026 年 11 月 18 日重新核对：[中国区公开查询](https://itunes.apple.com/lookup?id=6753895889&country=cn&entity=software&timestamp=20261118)列出 **2.0.6**，最低 iOS / iPadOS 15.0。公开更新新增 iCloud 备份恢复：先导出全部云端副本，再选择所需备份处理同步冲突；并加强完整性校验、保留原始副本与中断后继续恢复的保护，改进导出进度、失败提示和设置指引。以上是发行说明范围，不表示本文已执行真实备份恢复或逐设备验收。

以下保留先前版本的核对日期和更新记录，便于辨认历史适用条件。

2026 年 11 月 14 日核对：中国区 App Store 版本为 **2.0.5**，最低要求 iOS / iPadOS 15.0。本文根据 [漫阅官方商店页面](https://apps.apple.com/cn/app/id6753895889)、[Apple 公共查询接口](https://itunes.apple.com/lookup?id=6753895889&country=cn&entity=software&timestamp=20261110)与项目功能入口整理，未作真机实测声明。

## 2.0.5 的公开更新（历史记录）

本地与 WiFi 漫画导入改进大文件处理，WiFi 单文件上限提高至 2 GB；这项上限不表示所有来源或格式都以同样方式导入。更新还改善 EPUB 图片页序与漫画排序、渲染与连续预加载、后台阅读记录同步，以及 iPad 窗口缩放、弹窗定位和旋转后的点击响应。这里记录公开更新范围，具体结果仍需用自己的小文件及安装版本检查，不把更新说明写成已完成逐项真机验收。
