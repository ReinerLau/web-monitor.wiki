# 安装 TypeScirpt

```shell
pnpm add -D typescript
```

# 命令

```shell
tsc --watch
```

- --watch: 监听模式

# 配置

```json
// tsconfig.json
{
  "compilerOptions": {
    "noEmit": true,
    "skipLibCheck": true
  },
}
```

- noEmit: 不要生成编译后的文件
- skipLibCheck：跳过对第三方库的类型校验