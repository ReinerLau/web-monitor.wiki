# 准备工作

```shell
npm config set registry https://registry.npmjs.org/
```

```shell
npm login
```

# 区分开发环境与生产环境的入口

```json
// package.json
{
    "main": "src/index.ts",
    "publishConfig": {
        "main": "dist/index.mjs",
        "types": "dist/index.d.mts"
    }
}
```

[参考](https://pnpm.io/package_json#publishconfig)

# 指定要发布的文件

```json
// package.json
{
    "files":[
        "dist"
    ]
}
```

# 发布

```shell
pnpm --filter '@imrobot/*' publish --access public
```

自动将 workspace 替换为对应包中 package.json 定义的 version 版本号

- access: 没有交钱的话只能发布为 public 包
- filter: 指定要发布的包

# 删除包或版本

```shell
npm unpublish
```
