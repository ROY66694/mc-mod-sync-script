# mc-mod-sync-script

Minecraft 1.7.10 脚本端局域网模组同步的**自动更新源**。

## 工作原理

- 客户端 `lan_sync.ps1` 启动时会先读取本仓库的 `latest.json`（失败会自动换 jsDelivr 镜像）。
- `latest.json` 里的 `zipUrl` 指向更新包直链，`sha256` 是更新包的校验值。
- 客户端下载 zip、校验 sha256 通过后，解压到临时目录，备份旧文件到 `更新备份\时间\`，再覆盖以下程序文件：
  - `lan_sync.ps1`
  - `ui.html`
  - `start.bat` → 本地 `启动脚本端.bat`
  - `usage.md` → 本地 `使用说明.md`
- 不会改动 `脚本端配置.json`、`脚本端日志.txt`、`实例路径.txt`、存档和模组。
- `模组同步.exe` 启动器不参与自动更新，需要时由作者重新打包。

## 当前版本

`2026.12.23.1`
