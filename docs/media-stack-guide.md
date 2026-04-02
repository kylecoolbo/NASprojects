# NAS 媒体方案整理

本文档整理一套适合家庭 NAS 的媒体管理方案，目标组件为：

- `MoviePilot`：负责自动化订阅、整理、入库
- `qBittorrent`：负责 BT 下载
- `Infuse`：负责 Apple TV / iPhone / iPad / Mac 播放

本文档只覆盖合法自有内容、公开可用资源或你有权使用的数据源。对于私有追踪站、邀请码站、受限站点或可能涉及未授权内容获取的接入细节，不在本文档中提供。

另外，本文档已经参考过你之前的本地手册，并保留了你原先环境里比较关键的约定：

- `MoviePilot`: `13000`
- `qBittorrent`: `8085`
- `Emby`: `8096`
- `Jellyfin`: `8196`
- `WebDAV`: `5005`

## 1. 推荐架构

推荐链路如下：

`资源站/索引器（合法来源） -> MoviePilot -> qBittorrent -> 下载目录 -> 媒体整理目录 -> Infuse`

建议把“下载目录”和“媒体库目录”分开：

- 下载目录：给 `qBittorrent` 使用，保存未整理种子内容
- 媒体库目录：给 `MoviePilot` 整理后输出，供 `Infuse` 扫描和播放

如果你是群晖或其他 Linux NAS，推荐类似目录：

```text
/volume1/docker/moviepilot
/volume1/docker/qbittorrent
/volume1/downloads/torrents
/volume1/media/movies
/volume1/media/tv
```

你旧手册里提到的人工投递方式也可以保留，只是建议统一规范目录：

```text
/Media/downloads/电影
/Media/downloads/电视剧
```

手动放入后再交给 `MoviePilot` 或媒体服务器整理，比直接把杂乱文件暴露给 `Infuse` 更稳。

## 2. 目录规划

建议统一使用下面的目录结构：

```text
/volume1/docker
  /moviepilot
    /config
  /qbittorrent
    /config

/volume1/downloads
  /torrents
    /incomplete
    /complete

/volume1/media
  /movies
  /tv
```

关键原则：

- `MoviePilot` 和 `qBittorrent` 容器内必须看到一致的下载路径
- `MoviePilot` 整理输出目录不要直接指向未完成下载目录
- `Infuse` 优先挂载整理后的媒体库，而不是 BT 下载目录

## 3. Docker Compose 示例

示例文件：

- [docker-compose.media-stack.example.yml](/D:/NASprojects/docker-compose.media-stack.example.yml)

你需要至少替换这些变量：

- `PUID`
- `PGID`
- `TZ`
- 宿主机目录挂载路径
- `QBITTORRENT_WEBUI_USERNAME`
- `QBITTORRENT_WEBUI_PASSWORD`
- `MOVIEPILOT_AUTH_SITE`

## 4. 部署顺序

推荐按下面顺序部署：

1. 先部署 `qBittorrent`
2. 确认 WebUI 可访问，下载目录正常写入
3. 再部署 `MoviePilot`
4. 在 `MoviePilot` 中配置下载器为 `qBittorrent` WebUI
5. 配置整理规则，把电影和剧集输出到 `/media/movies`、`/media/tv`
6. 最后让 `Infuse` 连接整理后的媒体目录或媒体服务

如果你要尽量贴近旧环境，端口可以改成：

1. `MoviePilot -> 13000`
2. `qBittorrent -> 8085`
3. `Emby -> 8096`
4. `Jellyfin -> 8196`
5. `WebDAV -> 5005`

## 5. qBittorrent 配置建议

建议启用：

- WebUI
- 未完成下载目录：`/downloads/incomplete`
- 完成下载目录：`/downloads/complete`
- 自动管理分类

建议创建分类：

- `movies`
- `tv`

如果你想完全沿用旧习惯，可以把 WebUI 端口改成 `8085`。

如果你的 NAS 在内网环境运行：

- 只开放 WebUI 给局域网访问
- 修改默认用户名和密码
- 不要把 qBittorrent WebUI 直接暴露到公网

## 6. MoviePilot 配置建议

`MoviePilot` 需要重点确认三类路径：

- 下载器内路径
- `MoviePilot` 容器内路径
- 最终媒体库路径

最常见的问题不是功能本身，而是路径不一致。例如：

- `qBittorrent` 写入 `/downloads/complete`
- `MoviePilot` 却只看得到 `/volume1/downloads/complete`

这种情况下整理会失败。最佳做法是两个容器都挂载为相同容器内路径，例如统一用：

- `/downloads`
- `/media`

推荐在 `MoviePilot` 中完成这些设置：

- 下载器：`qBittorrent`
- 地址：`http://qbittorrent:8080`
- 用户名 / 密码：使用你自己设置的 WebUI 账号
- 媒体库根目录：`/media/movies` 和 `/media/tv`
- 硬链接优先：如果文件系统支持，优先使用硬链接，节省空间

如果原系统已经在用企业微信或其他机器人入口，也建议把“搜索/订阅入口”和“下载整理链路”分开管理，不要把下载器配置写死在多处。

## 7. Infuse 接入建议

`Infuse` 有三种比较常见的接法：

### 方案 A：直接连接 SMB/NFS 共享

适合：

- 只想播放，不需要额外媒体服务
- 架构尽量简单

优点：

- 组件少
- 维护简单
- 直接读取 NAS 上整理后的媒体文件

建议：

- 在 NAS 上共享 `/volume1/media`
- `Infuse` 中添加 SMB 共享
- 分别收藏电影和剧集目录

### 方案 B：通过 Jellyfin / Plex / Emby 给 Infuse 提供媒体服务

适合：

- 需要更完整的服务端元数据
- 多设备同步观看记录
- 远程访问需求更强

如果只是家庭内网播放，通常先从 SMB 直连开始更稳。

根据 Firecore 官方支持文档，`Infuse` 可以直接连接 `Plex`、`Emby`、`Jellyfin`，并支持媒体库访问、播放进度同步等能力。

### 方案 C：沿用你旧环境里的 WebDAV 接法

你之前的手册里已经明确写了 `Infuse` 通过 `WebDAV` 连接 NAS，这在 Apple 设备上也完全可行。

推荐做法：

- 在 NAS 上开启 `WebDAV`
- 使用 `5005` 端口
- 在 `Infuse` 中添加共享时选择 `WebDAV`
- 旧手册特别注明“不要选 HTTPS”，如果你现在还没有正确配置证书，可以先按纯内网 `WebDAV` 方式跑通
- 添加后只收藏 `Media` 下的电影和电视剧目录，不要收藏 `downloads`

如果后续你已经配好了证书和反向代理，再考虑切换为 HTTPS。

## 8. 路径映射范例

下面是一组比较稳妥的容器内路径映射思路：

```text
宿主机: /volume1/downloads/torrents -> 容器: /downloads
宿主机: /volume1/media              -> 容器: /media
```

这样在两个容器里都统一看到：

- `/downloads/incomplete`
- `/downloads/complete`
- `/media/movies`
- `/media/tv`

统一路径后，后续排障会轻松很多。

## 9. 运维建议

推荐保留以下习惯：

- 所有容器统一设置 `TZ`
- 配置目录单独挂载到 `/config`
- 使用固定版本镜像或至少记录当前版本
- 改动前备份 `MoviePilot` 和 `qBittorrent` 的配置目录

建议检查项：

- `MoviePilot` 是否能访问下载目录
- `MoviePilot` 是否能登录到 `qBittorrent` WebUI
- 下载完成后是否能自动整理到媒体库
- `Infuse` 是否连接的是整理后的媒体库，而不是下载临时目录
- `WebDAV` 只暴露了必要目录，没有把下载缓存目录一起暴露

## 10. 关于站点接入

本文档不提供私有追踪站、邀请站、封闭站点或可能涉及未授权内容获取的配置步骤，也不代写这类接入说明。

如果你有合规、合法、可公开使用的数据源，需要在仓库文档里预留位置，可以单独新增一节：

- 站点名称
- 登录方式
- Cookie 或 API 的存放方式
- 轮换策略
- 失效处理方式

但请只接入你有权使用的来源。

## 11. 推荐仓库结构

```text
docs/
  media-stack-guide.md
docker-compose.media-stack.example.yml
.env.example
```

## 参考资料

- MoviePilot GitHub: [jxxghp/MoviePilot](https://github.com/jxxghp/MoviePilot)
- MoviePilot Wiki: [wiki.movie-pilot.org](https://wiki.movie-pilot.org)
- qBittorrent 项目: [qbittorrent/qBittorrent](https://github.com/qbittorrent/qBittorrent)
- Infuse 官方支持: [Streaming from Plex, Emby, and Jellyfin](https://support.firecore.com/hc/en-us/articles/360006462093-Streaming-from-Plex-Emby-and-Jellyfin)
