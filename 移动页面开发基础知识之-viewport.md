相信很多人都是和我一样，在一开始做移动H5页面开发的时候都会参考现有的项目在head标签里面加上下面这句代码，来让页面内容变得像 “H5 页面”：
```
<meta name="viewport" content="width=device-width,initial-scale=1">
```
一直很好奇这行代码是如何工作的，最近一段时间为了彻底了解这里面的原理，我查阅了很多资料，根据官方文档和别人的文章弄明白了一些原理，这里结合自己的理解做一下总结。

我们在讨论 viewport 的时候首先会想到 H5 页面里面的 meta 标签，但是，其实 PC 页面也有 viewport 的概念，所以我们先从 PC 上的 viewport 谈起。

## PC 上的 viewport ##
> 在桌面浏览器中，viewport 指的是浏览器的可视区域大小，如果文档的大小超出 viewport 的大小，用户可以使用滚动条来移动 viewport 里面的内容。

浏览器的可视区域指的就是浏览器的窗口，事实上在 PC 端的 viewport 等同于浏览器窗口。它的功能是用来约束网站中最顶级包含块元素--html。

虽然 viewport 看不见摸不着，既不是 html 元素，也不是 css 样式，但是它却实实在在影响着页面的布局。

我们来看一个栗子：

![img](http://gtms03.alicdn.com/tps/i3/TB1vKxoKpXXXXcIXVXXOiLt8XXX-3000-2000.jpg)

在这个栗子中header和footer区块我设置成了width:100%，main区块设置成width:1600px，浏览器窗口大小是1440px，可以看到由于main区块比浏览器窗口的宽度要大，所以出现了滚动条。但是header和footer区块却没有撑大到和main区块一样宽，还是维持1440px的宽度。

要解释这个现象，我们必须要了解html里面的元素是如何获取它的宽度的，普通情况下，所有块级元素使用它们父元素宽度的100%，header元素的宽度是它父元素body的100%，body元素和它的父元素html一样宽，html宽度和浏览器窗口的宽度一样，所以header的宽度最终等于浏览器窗口的宽度。

咦，那关viewport什么事？实际上html元素的宽度是被viewport的宽度所限制的，html元素使用viewport宽度的100%。

### viewport 长宽的测量 ###

在PC端viewport的尺寸可以通过document.documentElement.clientWidth和-Height得到。

## 移动端的 viewport ##

现在手机浏览器的显示分辨率与桌面浏览器差不多，但是手机的尺寸比电脑要小很多。一个没做过响应式处理的网站，在手机和电脑上显示完全一样的内容，不可避免的会出现站点被缩小的现象。

为了让手机也能有良好的用户体验，移动端浏览器定义 viewport 的方式和 PC 端略有不同，移动端浏览器的 viewport 指的是决定整个页面布局的区域，它可以比浏览器窗口大，也可以比浏览器窗口小。用户通过双击或者双指操作改变 viewport 的缩放比率，使页面更容易被阅读。

![img](http://gtms02.alicdn.com/tps/i2/TB1VD5tKpXXXXaeXpXXOiLt8XXX-3000-2000.jpg)

对于 css 布局，页面宽度是以 viewport 作为基准而不是浏览器窗口。也就是说一个宽度为50%的块状元素，在用户放大或者缩小页面的时候，其宽度不会一直显示相对于窗口的50%，而是会填满整个窗口或小到看不见。

### 默认的 viewport ###

那么这个 viewport 在默认情况下是多少大呢？不同的设备、不同的浏览器都不相同， Safari 浏览器为980px，Opera 为850px，Android WebKit 为800px， IE 为974px。

### viewport 长宽的测量 ###

在移动端 viewport 的尺寸可以通过document.documentElement.clientWidth和-Height得到。

### 利用 meta 标签对 viewport 进行控制 ###

我们知道移动端的 viewport 的默认宽度要比浏览器可视区域宽，但在针对移动设备开发的页面时，我们需要让页面宽度和浏览器可视区域的宽度相同，为了实现这个效果，苹果在移动端的 Safari 上首先使用了 meta 标签来对 viewport 进行控制。

在苹果的规范中，meta viewport 有6个属性：

| 属性          | 描述           | 
| ------------- |:-------------:| 
| width         | viewport 的宽度（css像素），默认值为980px，可设置的范围为200到10000，也可以设置为代表设备宽度的常量device-width |
| height        | viewport 的长度（css像素），默认值是根据width属性和缩放比率计算出来的，可设置的范围为223到10000，也可以设置为代表设备宽度的常量device-height      | 
| initial-scale | viewport 的初始缩放比率，默认值是根据可视区域的大小和viewport的默认宽度计算出来的。可设置范围根据minimum-scale和maximum-scale属性值确定。  | 
| minimum-scale | viewport 的最小缩放比率，默认值为0.25，可设置范围为大于0小于等于10 ｜
| maximum-scale |   viewport 的最小缩放比率，默认值为5.0，可设置范围为大于0小于等于10| 
| user-scalable| 决定用户是否可以缩放页面，设置成yes允许缩放，设置成no不允许缩放，默认值为yes|


1、将 viewport 的宽度设置成浏览器可视区域宽度：

```
<meta name="viewport" content="width=device-width">
```
下图是这句代码在各大移动端浏览器上的测试结果：

![img](http://gtms04.alicdn.com/tps/i4/TB1F4CCKpXXXXXmXFXXXvuQ9pXX-1758-308.png)

可以看到设置width=device-width，所有浏览器都能把当前的 viewport 宽度变成浏览器可视区域的宽度，**但要注意的是，在iphone和ipad上，无论是竖屏还是横屏，宽度都是竖屏时浏览器可视区域的宽度。**

![img](http://gtms03.alicdn.com/tps/i3/TB1OdqDKpXXXXasaXXXiNCd8pXX-3000-4000.jpg)


2、将 viewport 的初始缩放比率设置为1.0：

```
<meta name="viewport" content="initial-scale=1.0">
```

下图是这句代码在各大移动端浏览器上的测试结果：

![img](http://gtms01.alicdn.com/tps/i1/TB1w5uGKpXXXXceXpXXXvuQ9pXX-1758-308.png)

测试结果表明 initial-scale=1.0 也能把当前的 viewport 宽度变成浏览器可视区域的宽度，但是在 windows phone 的 IE10 上 无论是竖屏还是横屏都把宽度设为竖屏时浏览器可视区域的宽度，不过这个问题在 IE11 上已经被修复了。

![img](http://gtms03.alicdn.com/tps/i3/TB1Xx54KpXXXXcKXXXX_vz_8XXX-3000-1992.jpg)

3、可以将宽度设置成一个具体的值：

```
<meta name="viewport" content="width=360">
```

不过并不建议这么做，除非你的页面是专门为某一特殊设备制作的。 否则在其他设备上页面会不可避免的被拉伸或者缩小。

4、width 和 initial-scale=1.0 同时设置

```
<meta name="viewport" content="width=400, initial-scale=1.0">
```

width=400 表示把当前 viewport 的宽度设为400px，initial-scale=1.0 则表示把当前viewport 的宽度设为浏览器可视区域的宽度，那么浏览器到底该服从哪个命令呢？是书写顺序在后面的那个吗？不是。当遇到这种情况时，浏览器会取它们两个中较大的那个值。例如，当width=400，浏览器可视区域的宽度为375时，取的是400；当width=300， 浏览器可视区域的宽度为375时，取的是浏览器可视区域的宽度。

![img](http://gtms03.alicdn.com/tps/i3/TB13Wi8KpXXXXbGXXXXOiLt8XXX-3000-2000.jpg)

总结一下，要把当前的 viewport 宽度设为浏览器可视区域的宽度，既可以设置 width=device-width，也可以设置 initial-scale=1.0，但这两者各有一个小缺陷，就是 iPhone、iPad 以及 IE 会横竖屏不分，通通以竖屏的浏览器可视区域宽度为准。所以，最完美的写法应该是，两者都写上去，这样就 initial-scale=1 解决了 iPhone、iPad 的毛病，width=device-width则解决了 IE 10 的毛病：

<meta name="viewport" content="width=device-width, initial-scale=1">

### 参考文档 ###

<https://developer.apple.com/library/safari/documentation/AppleApplications/Reference/SafariWebContent/UsingtheViewport/UsingtheViewport.html#//apple_ref/doc/uid/TP40006509-SW25>

<https://developer.apple.com/library/safari/documentation/AppleApplications/Reference/SafariHTMLRef/Articles/MetaTags.html#//apple_ref/doc/uid/TP40008193>

<http://www.quirksmode.org/mobile/viewports.html>

<http://www.quirksmode.org/mobile/viewports2.html>

<http://www.quirksmode.org/mobile/metaviewport/>

