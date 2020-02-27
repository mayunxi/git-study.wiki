## git版本控制系统
![](https://upload-images.jianshu.io/upload_images/21440240-b3ac89d8663b7a81.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

Workspace：工作区

Index/Stage：暂存区，也叫索引

Repository：仓库区（或本地仓库），也存储库

Remote：远程仓库

原文链接：https://www.yiibai.com/git/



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
```
远端确认开发没有问题合并到develop分支，并删除远端分支feature_xxx，本地feature_xxx也删除

```
git branch -d feature_xxx
到此此功能开发完成
．
．
．
N个功能开发完成，可以进行下一步进行版本发布
```
### 第三步　版本分支
```
git checkout develop  //切换到开发分支
git pull origin develop:develop　//远端分支develop更新到本地develop
git checkout -b release-v1.0 
git add .
git commit -m"create releasev1.0"
git push origin release-v1.0:release-v1.0
测试通过后程序发布，远端合并到master分支，并打上标签1.0，并合并到develop分支，然后本地删除本分支并更新master分支和develop分支
git checkout master (Switched to branch 'master')
git pull
git checkout delelop
git pull origin develop:develop 
git branch -d releasev1.0
Release branches：这个分支用来分布新版本。
从develop分支创建，完成后合并回develop与master分支。
这个分支上可以做一些非常小的bug修复，当然，你也可以禁止在这个分支做任何bug的修复工作，而只做版本发布的相关操作，例如设置版本号等操作，那样的话那些发现的小bug就必须放到下一个版本修复了。如果在这个分支上发现了大bug，那么也绝对不能在这个分支上改，需要Featrue分支上改，走正常的流程。

```
### 紧急修复分支
Hotfix branches：这个分支主要为修复线上特别紧急的bug准备的。必须从master分支创建，完成后合并回develop与master分支。
```
git checkout master  //切换到主分支
git checkout -b hotfix-v1.0.1 （创建并切换到hotfix-v1.0.1分支)
修复bug后，然后修改版本号，发布新版本。将这个分支分别合并回了develop与master分支后删除这个分支．
git add .
git commit -m"create releasev1.0"
git push origin release-v1.0:release-v1.0

```
## 总结图
上面策略最后汇成一张图
![git-model.png](https://upload-images.jianshu.io/upload_images/21440240-8ec094880d5bfee2.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


[分支管理的策略参考1](https://blog.csdn.net/shusheng0007/article/details/80791849#_12)

[分支管理的策略参考2](https://nvie.com/posts/a-successful-git-branching-model/)

## 常见问题
### 1.更新本地代码
```
git pull (git pull <远程主机名> <远程分支名>:<本地分支名>)

git pull origin develop:develop
```
### 2.本地分支和远程分支存在冲突

造成这种的原因可能是别人在你pull后由提交了新的，其中和你修改了同一个文件，导致冲突．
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
### 3. .gitignore规则不生效
.gitignore只能忽略那些原来没有被track的文件，如果某些文件已经被纳入了版本管理中，则修改.gitignore是无效的。

解决方法就是先把本地缓存删除（改变成未track状态），然后再提交:
```
git rm -r --cached .
git add .
git commit -m 'update .gitignore'
```
### 4. 常用
* 删除远程分支：git push origin --delete 分支名（remotes/origin/分支名）
* 查看分支来源：git reflog show [branch name]
```
stfz@stfz-desktop:~/myworkspace/gitlab/fz001-compareserver$ git reflog show release-v4.4
160f50a release-v4.4@{0}: commit: update
093d126 release-v4.4@{1}: commit: confid
e4af96c release-v4.4@{2}: commit: v4.4
c3cbfb8 release-v4.4@{3}: branch: Created from HEAD

```
上面可以看出release-v4.4分支第一次创建，MD5值的前七位为c3cbfb8，下面找下这个来源：
```
stfz@stfz-desktop:~/myworkspace/gitlab/fz001-compareserver$ git branch -vv
  develop       c3cbfb8 add note
  feature_no_DB cfb64a2 no_db
  master        f554dc1 [origin/master] first commit
  release-v4.3  12e6409 readme.md
* release-v4.4  160f50a update

```
可以看出MD5为c3cbfb8的是develop分支，所以release-v4.4来源于develop
### 冲突
* gitlab冲突说明：我们可以直接查看readme.txt的内容：
```
Git is a distributed version control system.
Git is free software distributed under the GPL.
Git has a mutable index called stage.
Git tracks changes of files.
<<<<<<< HEAD
Creating a new branch is quick & simple.
=======
Creating a new branch is quick AND simple.
>>>>>>> feature1
```
Git用<<<<<<<，=======，>>>>>>>标记出不同分支的内容，<<<<<<<和=======之间是目标分支的，=======和>>>>>>>之间是源分支的(github是反着的)