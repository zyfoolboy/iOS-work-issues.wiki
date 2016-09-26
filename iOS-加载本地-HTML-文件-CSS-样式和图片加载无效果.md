在开发的过程中，有时候需要加载一些 HTML 页面，对于不太复杂的界面，基本上都可以放到本地用 UIWebview 来加载，但是在开发过程中会碰到 UIWebview 加载出来的 HTML 页面没有图片和 CSS 样式

加载出来的效果如下图：
<p align="center"><img width="320" height="568" src="https://github.com/zyfoolboy/problems-of-work/blob/master/images/%E5%B1%8F%E5%B9%95%E6%88%AA%E5%9B%BE%202016-08-23%2019.57.37.png"></p>
出现这种问题一般是资源路径读取的问题，我们把包含 HTML 文件的文件夹拖入工程的时候一般情况下是这样的：
<p align="center"><img src="https://github.com/zyfoolboy/problems-of-work/blob/master/images/%E5%B1%8F%E5%B9%95%E6%88%AA%E5%9B%BE%202016-08-23%2019.52.59.png"></p>
一般情况下我们的 Added folders 选项都是选的 Create Groups 选项，工程中被加入的文件夹是黄颜色的
<p align="center"><img src="https://github.com/zyfoolboy/problems-of-work/blob/master/images/%E5%B1%8F%E5%B9%95%E6%88%AA%E5%9B%BE%202016-08-23%2019.53.18.png"></p>
问题就出在这个 Create Groups 上面，以这种方式加入工程的文件夹，文件夹下的文件在iOS沙盒中全都被保存在一个 mainBundle 根路径下，即不管加入项目的文件的目录结构如何，在 APP 中都可以通过 mainBundlePath/filename 来访问到，而原来的目录结构则不存在了。而 HTML 中的图片和 CSS 文件的引用方式写的则是绝对路径。因此 HTML 中的路径就不对，需要把引用文件的代码如：
```
href="css/min/home.min.css"
src="images/qq.gif"
```
全部替换为这种样式，不用写路径了
```
href="min.css"
src="qq.gif"
```
代码如下：

```
NSString *path = [[NSBundle mainBundle] pathForResource:@"index" ofType:@"html"];
NSString *htmlString = [NSString stringWithContentsOfFile:path encoding:NSUTF8StringEncoding error:nil];
NSString *basePath = [[NSBundle mainBundle] bundlePath];
NSURL *baseURL = [NSURL fileURLWithPath:basePath];
[self.webView loadHTMLString:htmlString baseURL:baseURL]；
```

这样工作量是很大的，还有一种办法就是在选择 Added folders 选项时选择 Create folder references 
<p align="center"><img src="https://github.com/zyfoolboy/problems-of-work/blob/master/images/%E5%B1%8F%E5%B9%95%E6%88%AA%E5%9B%BE%202016-08-23%2020.02.06.png"></p>
这时加入工程的文件夹是蓝颜色的
<p align="center"><img src="https://github.com/zyfoolboy/problems-of-work/blob/master/images/%E5%B1%8F%E5%B9%95%E6%88%AA%E5%9B%BE%202016-08-23%2019.58.37.png"></p>
这样，就可以正确的加载出我们想要的效果了
<p align="center"><img src="https://github.com/zyfoolboy/problems-of-work/blob/master/images/%E5%B1%8F%E5%B9%95%E6%88%AA%E5%9B%BE%202016-08-23%2019.59.40.png"></p>
代码如下：

```
UIWebView *webView = [[UIWebView alloc] initWithFrame:self.view.bounds];
webView.autoresizingMask = UIViewAutoresizingFlexibleHeight | UIViewAutoresizingFlexibleWidth;
webView.scrollView.bounces = NO;
webView.delegate = self;
[webView loadRequest:[NSURLRequest requestWithURL:[NSURL fileURLWithPath:[[NSBundle mainBundle] pathForResource:@"movie-item" ofType:@"html" inDirectory:@"web/movie"]]]];
[self.view addSubview:webView];
```

这时需要注意 HTML 文件路径要写正确。