在iOS开发中许多TableViewCell里面会添加一些UITextField用于让用户输入一些文本信息，但是在收起键盘的时候就会有一些问题出现，用常用的一些方法不太管用如:
```
- (void)touchesBegan:(NSSet<UITouch *> *)touches withEvent:(UIEvent *)event {
     [self.view endEditing:YES];
}
```
然后我们很容易想到的就是给tableView添加一个手势:
```
UITapGestureRecognizer *tableViewGesture = [[UITapGestureRecognizer alloc] initWithTarget:self action:@selector(tableViewTouchInSide)];
[self.subTableView addGestureRecognizer:tableViewGesture];

- (void)tableViewTouchInSide{
    // ------结束编辑，隐藏键盘
    [self.view endEditing:YES];
}
```
这样虽然点击tableview可以收起键盘了，但是tap手势覆盖了tableview里面自带的手势，于是就不执行tableview自己的点击方法，其实只需要加一句代码就可以解决这个问题
```
UITapGestureRecognizer *tableViewGesture = [[UITapGestureRecognizer alloc] initWithTarget:self action:@selector(tableViewTouchInSide)];
tableViewGesture.cancelsTouchesInView = NO;//是否取消点击处的其他action
[self.subTableView addGestureRecognizer:tableViewGesture];

- (void)tableViewTouchInSide{
    // ------结束编辑，隐藏键盘
    [self.view endEditing:YES];
}
```
把tap的cancelsTouchesInView属性设置为NO就可以了，这个属性设置为NO的作用是让点击手势触发时同时触发原有位置的事件，这样就不会导致tableview的事件被tap手势遮挡了。