# Answer for TerraMaster TOS

Apache Answer 是一个自托管问答、社区论坛和内部知识库平台，支持插件扩展。

## 应用信息

- 上游项目：https://answer.apache.org
- Docker 镜像：`answerdev/answer:latest`
- 架构：linux/amd64、linux/arm64（已通过 Docker Hub 多架构标签核验）

## 运行示例

```bash
docker run -d --name answer --restart unless-stopped -e TZ=Asia/Shanghai answerdev/answer:latest
```

官方 Docker 部署使用容器端口 80，并将 `/data` 持久化（默认包含 SQLite 数据库、缓存和上传文件）；本 TOS 包映射宿主端口 10037。

## 状态

- 本地说明材料已准备。
- TerraMaster 审核：未提交。
- 本仓库仅用于应用说明与打包准备。
