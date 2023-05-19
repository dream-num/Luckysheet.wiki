EN
【中文文档在下方】
## Introduction

Luckysheet export as XLSX file, the front end passes in the Luckysheet json, and the back end returns the XLSX file stream.

Online experience address: [Luckysheet Export Demo](http://luckysheet.lashuju.com/lucky/)

## Function

The following Luckysheet configurations already support exporting to xlsx files

### Cell

sheet.data[row][column]

- [x] v: the original value of the content
- [x] bg: background
- [x] ff: font
- [x] fc: font color
- [x] bl: bold font
- [x] it: font italic
- [x] fs: font size
- [x] cl: enable strikethrough
- [x] ht: center horizontally
- [x] vt: vertical center
- [x] tr: text rotation
- [x] tb: Text word wrapping
- [x] ct: number format (beta)
- [x] f: formula (beta)
- [ ] ps: comments
- [ ] rich text

### worksheet properties

- [x] sheet.defaultRowHeight: default row height
- [x] sheet.defaultColWidth: default column width
- [x] sheet.hyperlink: hyperlink

### worksheet configuration

- [x] sheet.config.borderInfo: border
- [x] sheet.config.merge: merge cells
- [x] sheet.config.rowlen: row height
- [x] sheet.config.columnlen: column width
- [x] sheet.config.rowhidden: hide rows
- [x] sheet.config.colhidden: Hidden columns

### workbook configuration

- [ ] scaling ratio
- [ ] Maximum line number
- [ ] Maximum column number
- [ ] Activate now
- [x] sheet name
- [ ] Activate selection
- [ ] Horizontal scroll bar position
- [ ] Vertical scroll bar position

## use

### 1. Download executable file

Download executable file `lucky-export-linux` and License file `SecretKey.txt` for deployment to linux server

Address: [to be released]

### 2. Upload to server

Use an FTP tool such as FileZilla to transfer the `lucky-export-linux` file to any empty directory on the server, such as the `/software/lucky` directory

Fix Permission denied issue
```shell
cd /software/lucky
chmod 777 lucky-export-linux
```

### 3. Start the service

startup parameters
- -p: port, [optional]
- -c: cross-domain settings, the domain name to open access, [optional]
- -l: License, [required]

linux
```shell
cd /software/lucky
# Run the test directly in the current window, -p can change the port as needed, -l fill in the License
./lucky-export-linux -p 3001  -l 614f7f38530171ea4f475c60aeeb6eb82e01088a152c48e9b3f2ee404acb2970209cd579bc45efdafc11b84184b4d07a073868f868247b36ba2c2b1bb29aa2b6e795472181c13cebf1aa9336ad19ee5557acc76afd64871880e09d4a6f99b4f3722ea8fdf9118cc4ec7d53fd21f36a4606601667122bf178318bbc8560fdc417067e8d39597bc2a383ca0c5f0722f23dd736a8dcf22377e2283a0ddb30175cf3973c9a1d9f73fd5634350bb159547f92a4ab930069ce953b9487ac4f99ff42ba7b06fda4089f0eddfcd7a814172d2a63deb0cb683397d692cd4292d8f93b71e19eecfb4481d6282744f32647e67d5274b2649c88712fcb513c191502546bcfb1

# Keep running in the background
nohup ./lucky-export-linux -p 3001  -l 614f7f38530171ea4f475c60aeeb6eb82e01088a152c48e9b3f2ee404acb2970209cd579bc45efdafc11b84184b4d07a073868f868247b36ba2c2b1bb29aa2b6e795472181c13cebf1aa9336ad19ee5557acc76afd64871880e09d4a6f99b4f3722ea8fdf9118cc4ec7d53fd21f36a4606601667122bf178318bbc8560fdc417067e8d39597bc2a383ca0c5f0722f23dd736a8dcf22377e2283a0ddb30175cf3973c9a1d9f73fd5634350bb159547f92a4ab930069ce953b9487ac4f99ff42ba7b06fda4089f0eddfcd7a814172d2a63deb0cb683397d692cd4292d8f93b71e19eecfb4481d6282744f32647e67d5274b2649c88712fcb513c191502546bcfb1
 >lucky-export-linux.out 2>&1 &
```
After execution, `Ctrl+C` can exit the interaction

Check whether the startup is successful
```shell
ps aux | grep lucky-export-linux
```

### 4. Front-end configuration

#### Option One
The front end of Luckysheet already supports the export button on the toolbar through configuration
```js
luckysheet. create({
     plugins:[{
         name: 'exportXlsx',
         config:{
             url:'http://[YOUR_SERVER_IP]:3001/luckyToXlsx'
         }
     }]
})
```
Among them, you need to update your own server interface address url

#### Option Two

custom export button
```html
<button id="export-xlsx">Export XLSX</button>
```

Listen and request the interface to export XLSX files
```js
const exportBtn = document. getElementById('export-xlsx');
exportBtn.addEventListener('click', fetchAndDownloadXlsx);

function downloadXlsx(data, filename) {
     const blob = new Blob([data], { type: 'application/vnd.openxmlformats-officedocument.spreadsheetml.sheet' });
     const url = URL.createObjectURL(blob);
     const link = document. createElement('a');
     link.href = url;
     link.download = filename;
     link. click();
     URL.revokeObjectURL(url);
}

function fetchAndDownloadXlsx(url,success,fail) {
     // Pay attention to initialize luckysheet in advance
     const luckyJson = luckysheet.toJson();

     fetch('http://localhost:3001/luckyToXlsx', {
         method: 'POST',
         headers: {
             'Content-Type': 'application/json'
         },
         body: JSON.stringify(luckyJson)
     })
         .then((response) => response.blob())
         .then((blob) => {
             if(blob.type === "application/vnd.openxmlformats-officedocument.spreadsheetml.sheet"){
                 const filename = luckyJson.title + '.xlsx';
                 downloadXlsx(blob, filename);
             }  
         })
         .catch((error) => {
             console.error('fetch error:', error);
         });
}
```
---
ZH
## 介绍

Luckysheet导出为XLSX文件，前端传入Luckysheet json，后端返回XLSX文件流。

在线体验地址：[Luckysheet 导出 Demo](http://luckysheet.lashuju.com/lucky/)

## 功能

以下Luckysheet的配置已支持导出到xlsx文件

### 单元格

sheet.data[row][column]

- [x] v: 内容的原始值
- [x] bg: 背景
- [x] ff: 字体
- [x] fc: 字体颜色
- [x] bl: 字体加粗
- [x] it: 字体斜体
- [x] fs: 字体大小
- [x] cl: 启用删除线
- [x] ht: 水平居中
- [x] vt: 垂直居中
- [x] tr: 文字旋转
- [x] tb: 文本自动换行
- [x] ct: 数字格式(beta)
- [x] f: 公式(beta)
- [ ] ps: 批注
- [ ] 富文本

### worksheet属性

- [x] sheet.defaultRowHeight：默认行高
- [x] sheet.defaultColWidth：默认列宽
- [x] sheet.hyperlink：超链接

### worksheet配置

- [x] sheet.config.borderInfo：边框
- [x] sheet.config.merge：合并单元格
- [x] sheet.config.rowlen：行高
- [x] sheet.config.columnlen：列宽
- [x] sheet.config.rowhidden：隐藏行
- [x] sheet.config.colhidden：隐藏列

### workbook配置

- [ ] 缩放比例
- [ ] 最大行号
- [ ] 最大列号
- [ ] 是否激活
- [x] sheet 名称
- [ ] 激活选区
- [ ] 横向滚动条位置
- [ ] 竖向滚动条位置

## 使用

### 1. 下载可执行文件

下载用于部署到linux服务器上的可执行文件 `lucky-export-linux` 和 License 文件 `SecretKey.txt`

地址：[待发布]

### 2. 上传到服务器

使用 FTP 工具比如 FileZilla，传输 `lucky-export-linux` 文件到服务器任意空白目录，比如`/software/lucky`目录下

修复 Permission denied 问题
```shell
cd /software/lucky
chmod 777 lucky-export-linux
```

### 3. 启动服务

启动参数
- -p: 端口，[可选]
- -c: 跨域设置，要开放访问的域名，[可选]
- -l：License，[必传]

linux
```shell
cd /software/lucky
# 当前窗口直接运行测试，-p 可以根据需要更改端口，-l 填入License
./lucky-export-linux -p 3001 -l 614f7f38530171ea4f475c60aeeb6eb82e01088a152c48e9b3f2ee404acb2970209cd579bc45efdafc11b84184b4d07a073868f868247b36ba2c2b1bb29aa2b6e795472181c13cebf1aa9336ad19ee5557acc76afd64871880e09d4a6f99b4f3722ea8fdf9118cc4ec7d53fd21f36a4606601667122bf178318bbc8560fdc417067e8d39597bc2a383ca0c5f0722f23dd736a8dcf22377e2283a0ddb30175cf3973c9a1d9f73fd5634350bb159547f92a4ab930069ce953b9487ac4f99ff42ba7b06fda4089f0eddfcd7a814172d2a63deb0cb683397d692cd4292d8f93b71e19eecfb4481d6282744f32647e67d5274b2649c88712fcb513c191502546bcfb1
# 保持后台运行
nohup ./lucky-export-linux -p 3001 -l 614f7f38530171ea4f475c60aeeb6eb82e01088a152c48e9b3f2ee404acb2970209cd579bc45efdafc11b84184b4d07a073868f868247b36ba2c2b1bb29aa2b6e795472181c13cebf1aa9336ad19ee5557acc76afd64871880e09d4a6f99b4f3722ea8fdf9118cc4ec7d53fd21f36a4606601667122bf178318bbc8560fdc417067e8d39597bc2a383ca0c5f0722f23dd736a8dcf22377e2283a0ddb30175cf3973c9a1d9f73fd5634350bb159547f92a4ab930069ce953b9487ac4f99ff42ba7b06fda4089f0eddfcd7a814172d2a63deb0cb683397d692cd4292d8f93b71e19eecfb4481d6282744f32647e67d5274b2649c88712fcb513c191502546bcfb1 >lucky-export-linux.out 2>&1 &
```
执行后 `Ctrl+C` 退出交互即可

查询是否启动成功
```shell
ps aux|grep lucky-export-linux
```

### 4. 前端配置

#### 方案一
Luckysheet前端已经支持通过配置开启工具栏的导出按钮
```js
luckysheet.create({
    plugins:[{
        name:'exportXlsx',
        config:{
            url:'http://[YOUR_SERVER_IP]:3001/luckyToXlsx'
        }
    }]
})
```
其中需要更新自己服务器接口地址url

#### 方案二

自定义导出按钮
```html
<button id="export-xlsx">Export XLSX</button>
```

监听并请求接口导出XLSX文件
```js
const exportBtn = document.getElementById('export-xlsx');
exportBtn.addEventListener('click', fetchAndDownloadXlsx);

function downloadXlsx(data, filename) {
    const blob = new Blob([data], { type: 'application/vnd.openxmlformats-officedocument.spreadsheetml.sheet' });
    const url = URL.createObjectURL(blob);
    const link = document.createElement('a');
    link.href = url;
    link.download = filename;
    link.click();
    URL.revokeObjectURL(url);
}

function fetchAndDownloadXlsx(url,success,fail) {
    // 注意提前初始化luckysheet
    const luckyJson = luckysheet.toJson();

    fetch('http://localhost:3001/luckyToXlsx', {
        method: 'POST',
        headers: {
            'Content-Type': 'application/json'
        },
        body: JSON.stringify(luckyJson)
    })
        .then((response) => response.blob())
        .then((blob) => {
             if(blob.type === "application/vnd.openxmlformats-officedocument.spreadsheetml.sheet"){
                 const filename = luckyJson.title + '.xlsx';
                 downloadXlsx(blob, filename);
             }
        })
        .catch((error) => {
            console.error('fetch error:', error);
        });
}
```