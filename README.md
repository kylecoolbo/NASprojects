# NASprojects

这个仓库用于整理家庭 NAS 影音方案，当前记录的核心组件包括：

- `MoviePilot`
- `qBittorrent`
- `Infuse`

建议从这里开始：

- [部署与维护文档](D:/NASprojects/docs/media-stack-guide.md)
- [Docker Compose 示例](D:/NASprojects/docker-compose.media-stack.example.yml)
- [环境变量模板](D:/NASprojects/.env.example)

## 当前方案摘要

当前这套方案已经按“自动刷流”和“正式收藏”分开：

- 自动刷流目录：`/media/downloads/刷流`
- 普通下载缓冲目录：`/media/downloads/BT下载`
- 正式电影库：`/media/电影`
- 正式电视剧库：`/media/电视剧`

当前规则重点：

- MoviePilot 刷流插件统一保存到 `刷流`
- qBittorrent 已建立 `刷流` 分类并指向 `/media/downloads/刷流`
- 刷流任务不再直接下载到 `downloads/电影` 或 `downloads/电视剧`
- `BT下载` 已从自动整理链路中移除，不再自动推进正式媒体库

## 最近修复

本轮已完成这些问题修复：

- 修复仓库文档链接错误导致的 404
- 修复部署文档入口不可用
- 清理错位进入正式媒体库的刷流内容
- 清理 `downloads` 残留刷流文件
- 修复 qBittorrent 未配置自动删种的问题
- 修复 MoviePilot 刷流任务落入错误目录的问题
- 将 NAS 占用压回到 `50%` 以下

## 当前状态

截至 2026-04-11，本次实际落地后的关键状态：

- NAS 占用约 `49.69%`
- qBittorrent 当前任务数：`0`
- `downloads` 下当前保留：
  - `BT下载`
  - `刷流`

## 说明

这个仓库只记录你自己的 NAS 部署、目录规划、维护和排障经验，不包含任何私有站点账号、Cookie、Passkey、邀请码或其他敏感接入信息。
