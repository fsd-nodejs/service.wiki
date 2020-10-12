## 前言
小编曾是 Koa 的 Contributor。也基于 Koa 自己搭建过 Web 框架，整过亿级流量的服务，单台4和机器 QPS 去到15000(前面就简单水一下……^_^)

从 egg.js 1.x 到 egg.js 2.x 再到 midway 1.x midway 2.x 一路玩过来，颇有些波折。今天主要记录下从 midway 1.x 到 midway 2.x 迁移到一些坑点。

## 目录别名映射
在 JS/TS 项目中，我们都喜欢配置路径别名，以便于深层减少 `../../` 都使用，使得 import 的时候，代码显得更简洁一些。
在 midway 1.x 中，按照官方文档[在 tsconfig.json 中配置了 paths 无效](https://eggjs.org/zh-cn/tutorials/typescript.html#%E5%9C%A8-tsconfigjson-%E4%B8%AD%E9%85%8D%E7%BD%AE%E4%BA%86-paths-%E6%97%A0%E6%95%88) 配置即可

而在 midway 2.x 中，情况有些变化，项目启动最先加载的文件不再是 `plugin.ts` 而是 `configuration.ts`。
所以更改配置的位置即可

`src/configuration.ts`
```typescript
// eslint-disable-next-line node/no-unpublished-import
import 'tsconfig-paths/register';
.
.
.
```

## config 中 match 和 ignore 不生效