# bitmagnet-ng 懒猫应用

把 [bitmagnet-ng](https://github.com/Harry2687/bitmagnet-ng) 打包为懒猫微服 LPK 应用。

## 安装与使用

1. 安装应用后打开 `bitmagnet`。
2. 首次启动后 DHT 爬虫会自动运行，稍候即可在 Web 界面看到结果。
3. 搜索、分类器、Torznab、GraphQL 等用法与上游一致，详见 [bitmagnet 文档](https://bitmagnet.io)。

## 自动构建与发布

- 手动运行：**Actions → Build bitmagnet-ng LPK → Run workflow**。
- 每天定时检查，以及推送到 `main` 时自动检查。
- 发现 `ghcr.io/harry2687/bitmagnet-ng` 有新版本时，自动构建 LPK 并发布 GitHub Release `v<version>`。
- 在 Release 中下载 `community.lazycat.app.bitmagnet-v<version>.lpk`。
- 不会发布到官方商店或私有商店。

## 文件

| 文件 | 说明 |
| --- | --- |
| `package.yml` | 包名、版本、介绍、许可证与多语言信息 |
| `lzc-manifest.yml` | 子域名、路由与 bitmagnet / postgres 服务 |
| `lzc-build.yml` | LPK 构建配置 |
| `icon.png` | 应用图标 |
| `.github/lazycat-action.yml` | 版本来源与镜像更新配置 |
| `.github/workflows/lazycat.yml` | 自动构建与发布工作流 |

## 数据与端口

- Web UI 端口：`3333`。
- 持久化目录：`/lzcapp/var/bitmagnet`（配置与数据）、`/lzcapp/var/postgres`（数据库）。
- 卸载应用会删除上述数据，请定期备份。

## 许可

与上游保持一致，采用 [MIT License](https://github.com/Harry2687/bitmagnet-ng/blob/main/LICENSE)。
