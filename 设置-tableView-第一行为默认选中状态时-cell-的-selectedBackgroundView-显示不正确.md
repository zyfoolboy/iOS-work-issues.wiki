在开发过程中，一般经常遇到进入界面时第一行 cell 默认是选中状态的 tableview 如下图:
<p align="center"><img src="https://github.com/zyfoolboy/problems-of-work/blob/master/images/Screen%20Shot%202016-08-25%20at%20%E4%B8%8B%E5%8D%885.06.33.png"></p>
我首先想到的是在 tableview 的代理方法 `- (UITableViewCell *)tableView:(UITableView *)tableView cellForRowAtIndexPath:(NSIndexPath *)indexPath` 中对 cell 进行的 selectedBackgroundView 进行设置
```
cell.selectionStyle = UITableViewCellSelectionStyleDefault;
cell.selectedBackgroundView = self.cellSelectedBackGroundView;
```
self.cellSelectedBackGroundView 初始化代码如下:
```
- (UIView *)cellSelectedBackGroundView {
    if (!_cellSelectedBackGroundView) {
        _cellSelectedBackGroundView = [UIView new];
        UIView *label = [UIView new];
        label.backgroundColor = [UIColor colorWithRed:1.000 green:0.400 blue:0.216 alpha:1.000];
        [_cellSelectedBackGroundView addSubview:label];
        [label mas_makeConstraints:^(MASConstraintMaker *make) {
            make.top.equalTo(label.superview);
            make.left.equalTo(label.superview);
            make.bottom.equalTo(label.superview);
            make.width.mas_equalTo(@5);
        }];
        UIView *topline = [UIView new];
        //R:0.78 G:0.78 B:0.8
        topline.backgroundColor = [UIColor colorWithRed:0.78 green:0.78 blue:0.8 alpha:1.000];
        [_cellSelectedBackGroundView addSubview:topline];
        [topline mas_makeConstraints:^(MASConstraintMaker *make) {
            make.top.equalTo(label.superview);
            make.left.equalTo(label.superview);
            make.right.equalTo(label.superview);
            make.height.mas_equalTo(@0.5);
        }];
        
        UIView *bottomline = [UIView new];
        bottomline.backgroundColor = [UIColor colorWithRed:0.78 green:0.78 blue:0.8 alpha:1.000];
        [_cellSelectedBackGroundView addSubview:bottomline];
        [bottomline mas_makeConstraints:^(MASConstraintMaker *make) {
            make.bottom.equalTo(label.superview);
            make.left.equalTo(label.superview);
            make.right.equalTo(label.superview);
            make.height.mas_equalTo(@0.5);
        }];
    }
    return _cellSelectedBackGroundView;
}
```
在请求完网络数据的时候先对 tableview 进行刷新，然后设置第一行为选中状态：
```
[self.leftTableView reloadData];
[self.leftTableView selectRowAtIndexPath:[NSIndexPath indexPathForRow:0 inSection:0] animated:YES scrollPosition:UITableViewScrollPositionNone];
[self tableView:self.leftTableView didSelectRowAtIndexPath:[NSIndexPath indexPathForItem:0 inSection:0]];
```
此时出来的效果如下：
<p align="center"><img src="https://github.com/zyfoolboy/problems-of-work/blob/master/images/Screen%20Shot%202016-08-25%20at%20%E4%B8%8B%E5%8D%885.08.30.png"></p>
再点击别的 cell 却可以正常显示
<p align="center"><img src="https://github.com/zyfoolboy/problems-of-work/blob/master/images/Screen%20Shot%202016-08-25%20at%20%E4%B8%8B%E5%8D%885.08.59.png"></p>
最后试了各种方法终于达到预期效果了，解决办法是在 
```
[self.leftTableView reloadData];
[self.leftTableView selectRowAtIndexPath:[NSIndexPath indexPathForRow:0 inSection:0] animated:YES scrollPosition:UITableViewScrollPositionNone];
```
之间加一句代码:<br/>
`[self.leftTableView cellForRowAtIndexPath:[NSIndexPath indexPathForItem:0 inSection:0]];`<br/>
####下面来分析一下原因：


