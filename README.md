# Offen for TerraMaster TOS


## 应用信息

- 上游项目：https://www.offen.dev/
- Docker 镜像：`offen/offen:development`
- 架构：linux/amd64、linux/arm64（已通过 Docker Hub 多架构标签核验）

## 运行示例

Offen Fair Web Analytics 是自托管、隐私友好的网站分析服务，提供 Web 仪表盘和 SQLite 数据库。官方容器监听 80，NAS 映射端口为 10004；数据库持久化到 `/var/opt/offen`，证书缓存持久化到 `/var/www/.cache`。

```bash
docker run -d --name offen --restart unless-stopped -e TZ=Asia/Shanghai offen/offen:development
```

请按上游文档配置持久化目录和端口；仓库不包含密码、令牌或私钥。

## 状态

