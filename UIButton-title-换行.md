1.xib/storyboard 中：

在 Line Break 中选择 Word Wrap,然后在 title 文字中用 Optional + Enter 换行

2.纯代码：

设置
```
btn.titleLabel.lineBreakMode = NSLineBreakByWordWrapping;
```
设置文字的时候用 \n 即可