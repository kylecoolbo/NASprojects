# NASprojects

这个仓库用于整理家庭 NAS 媒体方案，当前包含：

- `MoviePilot`
- `qBittorrent`
- `Infuse`

推荐从这里开始：

- [部署文档](docs/media-stack-guide.md)
- [Docker Compose 示例](docker-compose.media-stack.example.yml)
- [环境变量模板](.env.example)

## 当前内容

仓库内容以通用、可落地的家庭媒体方案为主，覆盖：

- 目录规划
- Docker Compose 部署
- `MoviePilot -> qBittorrent -> Infuse` 的串联方式
- 路径映射和运维建议
- 基于旧手册整理出的历史端口约定

不包含私有追踪站、邀请站或其他可能涉及未授权内容获取的接入说明。

## 历史端口约定

根据旧手册，原先环境常见端口如下：

- `MoviePilot`: `13000`
- `qBittorrent`: `8085`
- `Emby`: `8096`
- `Jellyfin`: `8196`
- `WebDAV`: `5005`

如果你准备继续沿用旧环境，建议优先保持这些端口不变，迁移成本最低。
