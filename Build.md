EN 【中文文档在下方】
# How to manually package Luckysheet source code?

## Need

The official case of Luckysheet uses the CDN version, which is relatively old, and the latest feature additions and bug fixes have not been submitted to the CDN. Therefore, if you want to try the latest features, it is recommended to package manually.

## Steps

1. Pull the latest code
```shell
git clone https://github.com/dream-num/Luckysheet
```
2. Install dependencies
```shell
npm i
```
3. Pack
```shell
npm run build
```

---
ZH

# 如何手动打包Luckysheet源码？

## 需求

Luckysheet官方案例使用了CDN的版本，此版本较旧，最新的功能新增和BUG修复并没有提交到CDN。所以，如果要尝试最新的功能，建议手动打包。

## 步骤

1. 拉取最新代码
```shell
git clone https://github.com/dream-num/Luckysheet
```
2. 安装依赖
```shell
npm i
```
3. 打包
```shell
npm run build
```