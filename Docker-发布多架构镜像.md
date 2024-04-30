# 创建 Buildx 构建器实例

```shell
docker buildx create --use
```

# 构建并发布多架构镜像

```shell
docker buildx build --platform linux/amd64,linux/arm64 -t <用户名>/<仓库名> . --push
```