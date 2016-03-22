最近在做一个app时有这样一个需求，点击textField弹出一个可以选择的列表，如下图<br/>
![](https://github.com/zyfoolboy/problems-of-work/blob/master/images/Screen%20Shot%202016-03-22%20at%20%E4%B8%8B%E5%8D%887.15.37.png)<br/>
然后我再xib中设置好布局之后，点击textField时tableView可以正常显示，但是选择的时候不能响应点击事件，点击tableView后tableView下面的Button却响应了点击事件，产生这个问题的原因是tableView加入了错误的View中，需要把tableview加入到viewController的子View中，该图下面三个View各有一个View,如果加到button下面的View中tableView就不能响应点击事件<br/>
![](https://github.com/zyfoolboy/problems-of-work/blob/master/images/%E5%B1%8F%E5%B9%95%E5%BF%AB%E7%85%A7%202016-03-22%20%E4%B8%8B%E5%8D%887.36.46.png)<br/>
