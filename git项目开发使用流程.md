### 第一步　开发分支
```
git clone 分支地址 （拉取远端分支到本地）
git checkout -b develop  （创建并切换到develop分支，作为开发分支，平行于master分支。）//GitHub官网上面的个人仓库是没有直接创建分支的按钮操作
git add .
git commit -m"create delelop branch"
git push origin develop:develop         (在远端建立开发分支)
```
### 第二步　功能分支
```
git checkout -b feature_xxx (创建并切换到feature_xxx分支,这种分支和我们程序员日常开发最为密切，称作功能分支。必须从develop分支创建，完成后合并回develop分支
在这个分支上进行开发，开发完成后，推送到远端
git add .
git commit -m “feature_xxx　done”
git push origin feature_xxx:feature_xxx
远端确认开发没有问题合并到develop分支，并删除远端分支feature_xxx，本地feature_xxx也删除
git branch -d feature_xxx
到此此功能开发完成
．
．
．
N个功能开发完成，可以发布一版程序时
```
### 第三步　版本分支
```
git checkout develop  //切换到开发分支
git pull origin develop:develop　//远端分支develop更新到本地develop
git checkout -b release-v1.0 
git add .
git commit -m"create releasev1.0"
git push origin release-v1.0:release-v1.0
Release branches：这个分支用来分布新版本。
从develop分支创建，完成后合并回develop与master分支。
这个分支上可以做一些非常小的bug修复，当然，你也可以禁止在这个分支做任何bug的修复工作，而只做版本发布的相关操作，例如设置版本号等操作，那样的话那些发现的小bug就必须放到下一个版本修复了。如果在这个分支上发现了大bug，那么也绝对不能在这个分支上改，需要Featrue分支上改，走正常的流程。

```
## 总结图
上面策略最后汇成一张图
![](https://raw.githubusercontent.com/mayunxi/git_resoure/master/git-model.png)
[分支管理的策略参考](https://blog.csdn.net/shusheng0007/article/details/80791849#_12)


## 常见问题
### 1.更新本地代码
```
git pull (相当于git pull orgin 当前分支:当前分支)
```
### 2.本地分支和远程分支存在冲突
* 当push时和远端存在冲突，怎么查看存在冲突

git fetch 从远程获取最新到本地，不会自动merge(git pull 会自动合并)，如下指令：
```
git fetch orgin master //从远程获取最新到本地
git log -p master ..origin/master //比较本地的master分支和origin/master分支的差别
git merge origin/master //进行合并
```
* 根据合并，解决冲突后，推送到远程分支
```
git add .
git commit -m"conflict fixed"  //标记解决什么冲突呢
git push 
```