在开发的过程中，有时候需要加载一些HTML页面，对于不太复杂的界面，基本上都可以放到本地用 UIWebview 来加载，在开发过程中我遇到了两个问题

1.UIWebview 加载出来的 HTML 页面没有图片和 CSS 样式

加载出来的效果如下图：

![](https://github.com/zyfoolboy/problems-of-work/blob/master/images/%E5%B1%8F%E5%B9%95%E6%88%AA%E5%9B%BE%202016-08-23%2019.57.37.png)

出现这种问题一般是资源路径读取的问题，我们把包含 HTML 文件的文件夹拖入工程的时候一般情况下是这样的：

！[]()