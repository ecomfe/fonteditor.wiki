百度字体编辑器支持从线上同步字体到本地，edp-webserver或者edpx-mobile最新版本增加了对字体同步的支持，具体设置如下。
在`font.baidu.com`字体项目中设置接受字体文件的服务地址：
![同步字体](http://mkwiser-wordpress.stor.sinaapp.com/uploads/2015/11/QQ%E6%88%AA%E5%9B%BE20151118112051.png)

在`edp-webserver-config.js`中增加以下配置：

```javascript
{
    location: /\.font(?:$|\?)/,
    handler: [
        fontsync({
            // fontName: 'fonteditor', // 接收字体的名字
            // fontType: 'ttf,woff', // 接收字体的类型
            // fontPath: 'src/common/css/fonts' // 字体存放目录
        })
    ]
},
```

如果使用`edpx-mobile`开发，则可以支持字体同步livereload，配置`edp-watch-config.js`，增加监控类型：

```javascript
var commonFilters = {
    staticFiles: '*.(tpl|html|js|coffee|less|styl|css|xml)',
    mediaFiles: '*.(gif|jpg|jpeg|png|swf|fla|mp3|ttf|woff|woff2)' 
    // 增加ttf和woff监控
};
```