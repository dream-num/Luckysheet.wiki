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