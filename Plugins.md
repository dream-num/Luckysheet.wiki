Export XLSX

## 介绍

Luckysheet导出到XLSX文件，前端传入luckysheet json，后端返回XLSX文件流。

在线体验地址：[Luckysheet Demo](https://dream-num.github.io/LuckysheetDemo/)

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
- [ ] sheet 名称
- [ ] 激活选区
- [ ] 横向滚动条位置
- [ ] 竖向滚动条位置

## 使用

### 1. 下载可执行文件

下载用于部署到linux服务器上的可执行文件 `lucky-export-linux` 

地址：[待发布]

### 2. 上传到服务器

使用 FTP 工具比如 FileZilla，传输 `lucky-export-linux` 文件到服务器任意空白目录，比如`/software/lucky`目录下

修复 Permission denied 问题
```shell
cd /software/lucky
chmod 777 lucky-export-linux
```

### 3. 启动服务
linux
```shell
cd /software/lucky
# 当前窗口直接运行测试，可以根据需要更改端口
./lucky-export-linux -p 3001
# 保持后台运行
nohup ./lucky-export-linux -p 3001 >lucky-export-linux.out 2>&1 &
```
执行后 `Ctrl+C` 退出交互即可

查询是否启动成功
```shell
ps aux|grep lucky-export-linux
```
打印出类似这样的信息就是启动成功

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
            const filename = luckyJson.title + '.xlsx';
            downloadXlsx(blob, filename);
        })
        .catch((error) => {
            console.error('fetch error:', error);
        });
}
```