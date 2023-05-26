EN 【中文文档在下方】

## Introduction
   Luckysheet Print Plugin

   Online experience address: [Luckysheet Export Demo](http://luckysheet.lashuju.com/lucky/)

## Function
   Print the current worksheet or selected range.


## Usage
1. Download the print plugin
   Download the print plug-in compressed package, unzip the file print.js and the temporary License file SecretKey.txt.

   Address: [Luckysheet Plugin Download](http://lucky.lashuju.com/index.html)

2. [Pull latest Origin Code of luckysheet](https://github.com/dream-num/Luckysheet)

3. Put it in the designated directory of the project

   Put print.js in luskysheet/src/expandPlugins/print folder.

4. Configuration

   The front end of Luckysheet already supports the print button on the toolbar through configuration，Perform the following configuration during project initialization：

```
luckysheet. create({
     plugins:[{
         name: 'print',
         config:{
            license: 'Your License(content of SecretKey.txt)'
         }
     }]
})
```

5. Code packaging


## Notice
   After the experience is complete, please contact sales to purchase a permanent license in time. Replace the License file SecretKey.txt.

ZH

## 介绍
Luckysheet打印插件

在线体验地址：[Luckysheet Print Demo](http://luckysheet.lashuju.com/lucky/)

## 功能
打印当前worksheet或者选取的范围


## 使用
1. 下载打印插件

   下载打印插件压缩包，解压出js文件 print.js 和 临时 License 文件 SecretKey.txt

   地址：[Luckysheet 插件下载](http://lucky.lashuju.com/index.html)

2. [拉取luckysheet最新源码](https://github.com/dream-num/Luckysheet)

3. 放到项目指定位置

   将print.js放到 luskysheet/src/expandPlugins/print 文件夹下

4. 配置

   luckysheet前端已经在工具栏配置打印按钮了，项目初始化时进行如下相应配置：
```
luckysheet.create({
     plugins:[{
         name: 'print',
         config:{
            license: 'Your License(SecretKey.txt文件中的字符串)'
         }
     }]
})
```

5.重新打包

## 注意
   体验完成之后，请及时联系销售购买永久License。替换 License 文件 SecretKey.txt。