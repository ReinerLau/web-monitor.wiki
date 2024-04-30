# 登录

```shell
docker login
```

# 创建仓库

1. 进入 https://hub.docker.com/
2. 点击 Create repository 按钮
3. 填写信息后点击 Create 按钮

![image](https://github.com/ReinerLau/imrobot-monitor/assets/103234074/e5b8a018-2243-42fd-821a-0b66b161b42c)

# 打标签

```shell
docker tag <已存在的镜像名> <用户名>/<仓库名>
```

# 推送

```shell
docker push <用户名>/<仓库名>
```

# 校验镜像是否上传成功

```shell
docker inspect <用户名>/<仓库名>
```


