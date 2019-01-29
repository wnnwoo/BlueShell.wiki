git log --pretty=oneline

git rev-parse --git-dir #show the .git folder name
git add .
git add filename
git add all
git add . -A

control + r # search the history command

git commit -s
git commit -m "msg"
git commit --amend # add the current file to the previous change list
git push

git bisect 是用二分法协助RD查找是哪笔check-in导致的错误的，请[参考](http://www.ruanyifeng.com/blog/2018/12/git-bisect.html)

git diff 文件格式说明，[link](https://www.jianshu.com/p/98829d4e996f)

git reset --hard HEAD^  用remote端最新code盖掉index区域的改动（已经add到index的改动）

git reset --hard 1094a 指定回到某个版本

git cherry-pick

git reflog 查找使用过的git command

Mac01:BlueShell wnnwoo$ git reflog
894474c (HEAD -> master) HEAD@{0}: reset: moving to HEAD^
fcdea80 (origin/master) HEAD@{1}: commit: fix build error
894474c (HEAD -> master) HEAD@{2}: commit: update basic operation
94e2258 HEAD@{3}: commit: Run the scheme testing
f305bac HEAD@{4}: commit: add generics test code
4acfba7 HEAD@{5}: commit: Add error handle
