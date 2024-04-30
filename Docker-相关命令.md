# 容器

## 查看正在运行的容器

```shell
docker ps
```

## 运行容器

```shell
docker run -p 3000:3000 <镜像名称>
```

# 镜像

## 拉取镜像

```shell
docker pull <镜像名称>
```

## 查看镜像

```shell
docker image ls
```

## 创建镜像

```shell
docker build -t <镜像名称> .
```

## 保存指定镜像为 tar 文件

```shell
docker save -o <保存路径/文件名.tar> <镜像名称>
```

## tar 文件转镜像

```shell
docker load -i <镜像文件路径/文件名.tar>
```

# docker compose

## 运行

```shell
docker-compose up -d
```