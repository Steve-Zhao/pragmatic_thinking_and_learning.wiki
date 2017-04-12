#### Git是一种分布式的版本控制系统，其主要优势是：  
* 每人都有一份版本库，无需联网也可以工作
* 创建分支简单高效，鼓励大量使用分支
#### Git的工作模式是：首先在工作区进行修改，然后提交到版本库的缓存区，最后进入本地版本库，如果需要，可以推送到远程版本库
#### Git是将版本库看作一个整体，所以回退的话也是对整个版本库回退，不存在单个文件的版本问题，所以需要大量创建分支，比如一个小feature一个分支，一个bug修改一个分支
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
