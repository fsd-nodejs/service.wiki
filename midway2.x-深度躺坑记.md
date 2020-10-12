## 前言
小编曾是 Koa 的 Contributor。也基于 Koa 自己搭建过 Web 框架，整过亿级流量的服务，单台4和机器 QPS 去到15000(前面就简单水一下……^_^)

从 egg.js 1.x 到 egg.js 2.x 再到 midway 1.x midway 2.x 一路玩过来，颇有些波折。今天主要记录下从 midway 1.x 到 midway 2.x 迁移到一些坑点。

## 目录别名映射
在 JS/TS 项目中，我们都喜欢配置路径别名，以便于深层减少 `../../` 都使用，使得 import 的时候，代码显得更简洁一些。