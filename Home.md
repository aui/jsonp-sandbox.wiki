# WEB 安全：JSONP 沙箱技术实现

2005 年 12 月，Bob Ippolito 正式提出 JSONP，以实现跨域请求 JSON 数据。目前 JSONP 已经是业界使用广泛的跨域数据获取方案。

## JSONP 原理

它的原理是通过 `<script>` 标签实现跨域加载服务器动态输出的脚本，并执行指定函数回传数据。例子如下：

```javascript
// 页面预先定义好函数
window._users = function(data) {
  console.log(data);
}
```

``` html
<!--请求 JSONP 脚本-->
<script src="http://api.example.net/users/aui/?callback=_users"></script>
```

```javascript
_users({
  id: 'aui',
  name: '糖饼',
  github: 'https://github.com/aui'
})
```

## 安全问题 

引用站外脚本会让任何内容有机会注入到网站中：

1. 如果 JSONP 源被黑客攻陷，网站也可能会受到攻击。
2. 如果传输过程中被运营商劫持，网站可能会弹出广告（这个问题非常具有中国特色）。

JSONP 到目前为止依然还是一个未列入标准的技术方案，有人提出定义 JSON-P 严格安全子集，使浏览器可以对 MIME 类别是 `application/json-p` 请求做强制处理，严格限定 JSONP 的权限，但是目前依然没有得到浏览器支持。

## 沙箱技术

### iframe

如果利用 `<iframe>` 创造一个新的执行环境来加载站外脚本，这样可以为 JSONP 提供一层简单的防御。

```javascript
window._users = function(data) {
  console.log(data);
}

var iframe = document.createElement('iframe');
iframe.style.display = 'none';
document.body.appendChild(iframe);

var contentDocument = iframe.contentWindow.document;
contentDocument.open();
contentDocument.write('<html><head>' +
    '<script>window._users = parent._users;</script>' +
    '<script src="http://api.example.net/users/aui/?callback=_users"></script>' +
    '</head><body></body></html>');
contentDocument.close();
```

但是 `<iframe>` 并非与页面完全隔离，攻击者使用 `top` 、 `parent` 等变量可以轻易的拿到页面的全局对象，使得防护失效。

### HTML5 sandbox

HTML5 为 `<iframe>` 提供了 `sandbox` 属性，通过指令来控制 `<iframe>` 的权限，`sandbox` 开启后默认会隔离与父页面访问，也禁止脚本运行，但可以通过 `sandbox="allow-scripts"` 开放受限制的脚本执行权限 。

启用 `sandbox="allow-scripts"` 后，页面与  `<iframe>`  通讯可以使用 HTML5 `parent.postMessage(message, targetOrigin)` 通讯。

```javascript
window._users = function(data) {
  console.log(data);
}

window.onmessage = function(event) {
    var data = event.data;
    window._users(data);
};

var iframe = document.createElement('iframe');
iframe.style.display = 'none';
iframe.sandbox = 'allow-scripts';
iframe.srcdoc = '<html><head>' +
    '<script>window._users = function(data) {'+
        'parent.postMessage(data, "*")' +
    '};</script>' +
    '<script src="http://api.example.net/users/aui/?callback=_users"></script>' +
    '</head><body></body></html>';

document.body.appendChild(iframe);
```

启用 `sandbox` 后，如果 JSONP 脚本窃取 Cookie 或者篡改父页面都会被浏览器阻止。

### IE 与 sandbox

IE 只有 IE10 以及更高版本支持 `sandbox`，在低版本 IE 浏览器中可以使用重写技术（override）来实现 `sandbox` 特性：重写 `top`、 `parent`、 `docuemnt` 等危险全局变量，使得外部脚本无法获取其引用。

#### 黑魔法

在 IE 中删除、重写内置全局变量，常规的操作都将会失败，例如：

```javascript
delete window.parent;
window.parent = undefined;
this.parent = undefined;
var parent = undefined;
console.log(parent.toString()); // [object Window]
```

但同名函数却可以覆盖，这也是已知的唯一方式：

```javascript
function parent(){}
console.log(parent.toString()); // function parent(){}
```

由于函数声明后会“提升”，沙箱内部如果要保存引用可以使用 `execScript` 结合闭包：

```javascript
(function(parent) {
    if (window.execScript) {
        execScript('function parent(){}');
    }
    console.log(parent.toString()); // [object Window]
})(parent);
console.log(parent.toString()); // function parent(){}
```

这样只有内部函数可以获取到父页面引用进行跨窗口通讯，而外部脚本无论如何也拿不到真正的 `parent` 了，从而实现与父窗口隔离。

为了安全起见还可以全部重写 `window` 可枚举的属性以绝后患：

```javascript
if (window.execScript) {
    var code = [];
    var blackList = window;
    for (var key in blackList) {
        code.push('function ' + key + '(){}');
    }
    code = code.join('');
    execScript(code);
}
```

上述代码似乎一切都考虑妥当了？然而 IE9 却有个致命的问题：`document` 对象是常量，无法被覆盖。由于 `<iframe>` 的 Cookie 是与父页面共享的，也就是说通过 `document.cookie` 可以轻松窃取到 Cookie。好在 IE9 可以访问 `document` 的构造函数，而 `document.cookie` 是原型上的一个 "getter" 属性，删除原型的方法即可：

```javascript
if (window.Document) {
    Object.keys(Document.prototype).forEach(function(key) {
        delete Document.prototype[key];
    });
}
console.log(document.cookie); // undefined
```

最后，IE9 虽然能够拿到 `document`，但是已经无法进行 DOM 操作了，不但无法访问 `document.cookie` 甚至连 `document.body` 都无法获取到了。

基于 sandbox 的 JSONP 加载器代码已经开源：<https://github.com/aui/jsonp-sandbox>

> 打个广告：
>
> 厦门欢乐逛前端团队正在寻找工程师（中、初级），无论是 Vue、AngularJS、Webpack、NodeJS、jQuery，团队中均有老司机可以和你交流，并且有桌面、移动、混合式等复用挑战性的前端项目等你来实战。