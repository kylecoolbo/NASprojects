# NAS 影音栈部署与维护指南

本文档记录当前 NAS 的 MoviePilot、qBittorrent、Infuse 方案，以及 2026-04-11 这次排障后的最终规则。

## 1. 当前架构

整体链路：

`MoviePilot -> qBittorrent -> downloads -> 媒体库 -> Infuse`

其中要明确分为两类目录：

- 下载区：给自动任务和临时任务使用
- 正式媒体库：给长期保留、刮削和播放使用

## 2. 当前目录规划

当前生效目录如下：

```text
/media/downloads/刷流
/media/downloads/BT下载
/media/电影
/media/电视剧
```

职责划分：

- `/media/downloads/刷流`
  - MoviePilot 自动刷流专用目录
  - 删除规则主要针对这里
- `/media/downloads/BT下载`
  - 普通下载缓冲区
  - 手动临时下载、未分类普通任务可放这里
- `/media/电影`
  - 正式电影收藏库
- `/media/电视剧`
  - 正式电视剧收藏库

## 3. 当前关键规则

### 刷流规则

本次修复后，MoviePilot 刷流相关任务应满足：

- 统一进入 `/media/downloads/刷流`
- qBittorrent 使用分类：`刷流`
- 删除规则只针对刷流目录内容
- 不再直接进入 `/media/downloads/电影`
- 不再直接进入 `/media/downloads/电视剧`
- 不再把刷流任务直接作为正式媒体库存储入口

### BT 下载规则

`BT下载` 现在不再承担自动刷流职责。

它的用途是：

- 普通下载缓冲区
- 手动临时下载目录
- 非刷流、非正式收藏任务的临时存放区

### 正式媒体库规则

`/media/电影` 和 `/media/电视剧` 只建议保存：

- 你自己长期保留的内容
- 确认要入库、要播放、要收藏的内容

不建议再把自动刷流任务直接落进这里。

## 4. 本次实际修复记录

### 文档问题

本次已修复：

- 仓库首页和部署文档之间的链接错误
- 页面中出现的 404 问题
- 文档内容乱码，统一为可维护文本

### 存储空间问题

本次排查确认了两类根因：

1. qBittorrent 之前没有正确启用自动删种
2. MoviePilot 自动刷流任务曾错误落入下载分类目录甚至正式媒体库，导致删种后空间没有真正释放

本次已完成：

- 清理 qBittorrent 中遗留刷流任务
- 清理 `downloads` 残留刷流文件
- 清理最近一周由 MoviePilot 自动整理进正式媒体库的大批刷流内容
- 将 NAS 占用压回到 `50%` 以下

截至 2026-04-11，清理后的共享卷状态约为：

- 已用：`1772.17 GB`
- 可用：`1794.23 GB`
- 使用率：`49.69%`

### qBittorrent 修复

本次已确认并处理：

- 建立分类：`刷流`
- 分类路径：`/media/downloads/刷流`
- 清空遗留任务
- 删种逻辑已重新启用

### MoviePilot 修复

本次已明确改动：

- `BrushFlow` 保存路径改为 `/media/downloads/刷流`
- `BrushFlowLowFreq` 保存路径改为 `/media/downloads/刷流`
- 两者的 `qb_category` 改为 `刷流`
- 两者启用 `clear_task`
- `Directories` 中电影、电视剧下载路径统一改为 `/media/downloads/刷流/`
- `BT下载` 已从自动整理链路移除
- `CloudLinkMonitor` 不再监控 `BT下载`
- `LibraryScraper` 不再扫描 `BT下载`
- `Danmu` 不再扫描 `BT下载`

## 5. 当前建议的使用方式

### 自动刷流

全部交给 MoviePilot 和 qBittorrent，统一走：

- `/media/downloads/刷流`

这部分内容默认可以视为“可删区”。

### 手动下载

如果你只是临时拉种、还没决定要不要长期保留，可以先放：

- `/media/downloads/BT下载`

确认值得长期保留后，再手动整理到：

- `/media/电影`
- `/media/电视剧`

### 正式收藏

只把真正需要长期保留、给 Infuse 播放的内容放入：

- `/media/电影`
- `/media/电视剧`

## 6. 后续维护检查项

后续如果再次出现爆存，优先按这个顺序排查：

1. qBittorrent 里是否存在未删除的刷流任务
2. `/media/downloads/刷流` 是否有大体积残留
3. 是否有最近自动整理进正式媒体库的异常目录
4. MoviePilot 刷流插件的保存路径是否仍然是 `/media/downloads/刷流`
5. qBittorrent 的 `刷流` 分类路径是否被改动

## 7. 参考

- MoviePilot GitHub: [jxxghp/MoviePilot](https://github.com/jxxghp/MoviePilot)
- MoviePilot Wiki: [wiki.movie-pilot.org](https://wiki.movie-pilot.org)
- qBittorrent: [qbittorrent/qBittorrent](https://github.com/qbittorrent/qBittorrent)
- Infuse 官方支持: [Streaming from Plex, Emby, and Jellyfin](https://support.firecore.com/hc/en-us/articles/360006462093-Streaming-from-Plex-Emby-and-Jellyfin)
