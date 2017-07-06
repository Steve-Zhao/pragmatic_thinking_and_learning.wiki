#### 这个Notes主要来源于[廖雪峰的Git教程](http://www.liaoxuefeng.com/wiki/0013739516305929606dd18361248578c67b8067c8c017b000)
#### Git是一种分布式的版本控制系统，其主要优势是：  
* 每人都有一份版本库，无需联网也可以工作
* 创建分支简单高效，鼓励大量使用分支
#### Git的工作模式是：首先在工作区进行修改，然后提交到版本库的缓存区，最后进入本地版本库，如果需要，可以推送到远程版本库
#### Git是将版本库看作一个整体，所以回退的话也是对整个版本库回退，不存在单个文件的版本问题，所以需要大量创建分支，比如一个小feature一个分支，一个bug修改一个分支
#### Git的每一个版本都是一长串sha1算出来的16进制数，是分布式为了避免不同版本库的冲突，使用时只要用前面的不产生歧义的几位就够了
#### Git的标签就是commit的别名，是一个指向commit的指针，目的是便于记忆和沟通
#### Git的ignore文件放在repo的根目录下，名为.gitignore，一般加入版本库方便管理
#### Git的用户配置文件位于~/.gitconfig，该配置适用于用户的所有库，通过git config --global alias创建的别名就在这个配置文件里。Git的库配置文件位于repo根目录下的.git/config
#### Git常用的命令：
* 获取在线帮助：git help command
* 创建版本库：git init
* 查看当前状态：git status
* 提交修改到版本库：git add file... || git add . || git commit -m "comment" || git commit -a -m "comment" file...
* 比较不同版本的区别：git diff ver1 ver2
    * >--代表工作区或者缓存区中的版本，HEAD，HEAD^代表版本库中的最新和倒数第二新的版本
* 丢弃工作区的修改：git checkout -- file
* 将缓存区的修改回退到工作区：git reset HEAD file
* 将工作区和缓存区的修改都清空：git reset --hard HEAD
* 删除文件需要先工作区rm，然后缓存区删除：git rm，最后提交：git commit -m "comment"
* 恢复已经删除的文件只需要回退到删除前的版本即可，如果刚刚删除，就用：git reset --hard HEAD^ 
* 查看修改日志：git log || git log --pretty=oneline || git log --pretty=online file
* 查看已经回退了部分的日志：git reflog
* 将远程库拉回来用：git clone 远程库的url
    * >如果不使用-o来指定远程库名字，远程库使用默认名origin
* 关联远程库用：git remote add origin 远程库的url，
    * >这时远程库被命名为origin，这是一个习惯名字，也可以使用其他任意名字，也可以使用git remote rename来改名字
* 取消远程库的关联：git remote remove origin
* 查看远程库的信息：git remote -v
* 查看当前分支情况：git branch
* 创建并切换到新的分支：git checkout -b feature1
    * >这个命令相当于下面两个命令的组合：git branch feature1 \+ git checkout feature1
* 不同的分支间切换：git checkout master
* 开发完成后需要merge回master分支：git merge feature1 (此时需要回到了master分支)
* 将远程master的改动merge回本地分支：git merge orgin master
* 删除分支：git branch -d feature1
* 强行删除一个没有合并的分支用：git branch -D unneeded-feature1
* 删除远程分支：git push origin :feature1
* 查看分支合并情况用：git log --graph --pretty=online (--abbrev-commit)
* 如果需要在git使用快速合并时不丢失分支合并信息，使用：git merge --no-ff -m "comment" feature1 (ff表示fast-forward)
* 保存恢复工作现场的命令是：git stash || git stash list || git stash apply || git stash drop || git stash pop
* 将远程某个分支拉到本地：git checkout -b feature1 origin/feature1
* 将本地分支推送到远程，若此时远程还没有这个分支：git push --set-upstream origin feature1
* 如果本地和远程分支已经一致，则简单使用如下命令来推和拉：git push || git pull
* 创建标签：git tag v1.0 <commit_id>，如果不制定commit_id，默认是HEAD
* 创建带有信息的标签：git tag -a v1.0 -m "This is for version 1.0" <commit_id>
* 删除本地标签：git tag -d v1.0
* 查看所有的标签：git tag
* 查看某个标签的信息：git show v1.0
* 将标签推送到远程：git push origin v1.0 || git push origin --tags
* 删除远程标签：git push origin :refs/tags/v1.0，不需要先在本地删除，可以直接删除远程的标签