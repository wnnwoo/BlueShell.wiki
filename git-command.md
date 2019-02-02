1. git log --pretty=oneline

* git log -1

2. git rev-parse --git-dir #show the .git folder name

3. git add .
git add filename
git add all
git add . -A

3. control + r # search the history command

4. git commit -s
* git commit -m "msg"
* git commit --amend # add the current file to the previous change list
* git push

5. git bisect 是用二分法协助RD查找是哪笔check-in导致的错误的，请[参考](http://www.ruanyifeng.com/blog/2018/12/git-bisect.html)

6. git diff 文件格式说明，[link](https://www.jianshu.com/p/98829d4e996f)

*  git diff HEAD -- readme.txt 

7. git reset --hard HEAD^  用remote端最新code盖掉index区域的改动（已经add到index的改动）

* git reset --hard 1094a 指定回到某个版本

8. git cherry-pick

9. git reflog 查找使用过的git command

* Mac01:BlueShell wnnwoo$ git reflog
* 894474c (HEAD -> master) HEAD@{0}: reset: moving to HEAD^
* fcdea80 (origin/master) HEAD@{1}: commit: fix build error
* 894474c (HEAD -> master) HEAD@{2}: commit: update basic operation
* 94e2258 HEAD@{3}: commit: Run the scheme testing
* f305bac HEAD@{4}: commit: add generics test code
* 4acfba7 HEAD@{5}: commit: Add error handle

10. git checkout -- readme.txt 丢弃工作区的改动

11. git reset HEAD readme.txt  暂存区的修改回退到工作区

12. git diff > abc.diff

13. git apply abc.diff
