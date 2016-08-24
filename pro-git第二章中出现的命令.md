pro-git第二章中出现的命令：

1 git init 
  p43
  功能：将当前目录变成本地仓库，会建立一个.git子目录
  如果是空目录，这就够了，如果不是，原来有文件，需要执行下面的命令对文件进行跟踪
  $ git add *.c
  $ git add LICENSE
  $ git commit -m 'initial project version
  这里假定只跟踪.c文件
  这里又出现了两个命令，git add和git commit，在后面介绍

2 git clone
  p44
  语法:git clone <远程仓库网址> [本地仓库名字]
  可选项决定本地仓库名字，否则用远程仓库的名字

3 git status
  p46
  可以加一个参数-s显示简短信息
  等价于 --short
 

4 git add
  p47
  语法：git add <文件名>


5 git diff
  p52
  不加参数，查看修改但没有staged的。
  比较的是工作区与暂存区的，看看暂存后都修改了什么。
  如果要比较暂存区与上次提交的内容，加 --staged
  即：git diff --staged
  staged可以用cached代替，意义一样。

6 git commit
  p54
  向本地数据库提交
  加参数 -v，会将diff显示在编辑器中。
  加参数 -m，编辑器不出现，后面的参数会作为提交信息。
  加参数 -a,前面不需要执行 git add

  参数--amend，可以将两次提交合并，算后面的。
  用在前面提交有遗漏。（p66）

7 git rm 
  p56

  删除文件命令。
  注意与外部删除的区别。
  外部删除，是从工作目录删除。这个是从工作目录和暂存区删除。
  但是，如果之前有暂存(git add)，是可以通过git checkout恢复的。
  git rm这个命令，是将文件从暂存区抹去，当然它也从工作目录删除。
  系统保护的是：以前暂存过，又修改过，必须加-f。这种情况，
  如果之前没有提交，现在又从从工作区和暂存区删除，就很危险，无法恢复。
  可以理解git rm为从暂存区和工作目录删除。
  外部删除是从工作目录删除。
  如果已经commit了（就是在本地仓库了），再git rm会怎么样？
  测试过，不能用git checkout恢复。

  如果只从暂存区删除，在工作区保留，用参数 --cached

  总结：git rm命令从工作区和暂存区删除。如果暂存后有修改，则必须加-f。
        如果只从暂存区删除，加参数--cached.


8 git mv
  p58
   
  重命名文件。
  注意如果要用外部重命名命令，应该象下面这样作

  $ mv README.md README
  $ git rm README.md
  $ git add README

  因为外部命令只及于工作目录，这里要涉及到暂存区。


9 git log
  p59

  查看commit历史

 
10 git reset HEAD
   p67
   
   从暂存区取消（不改变工作区中的内容）
   就是取消git add命令的结果。
   [执行了
    git reset HEAD b.txt --hard
    没有成功，显示：
    fatal: Cannot do hard reset with paths.
    不知何意。书上未见使用--hard的例子]


11 git checkout
   p68

   跟文件参数，是丢弃对文件的修改。
   是对工作区文件的操作。
   例:
   git checkout -- b.txt
   文件名前的空格是必须的。

   git checkout -b [branchname] [tagname]
   创建一个新的分支，注意参数-b，是branch意思
   例：git checkout -b version2 v2.0.0

12 git remote
   p69
   
   可以加参数 -v

13 remote add <shortname> <url>
   p70

14 git fetch [remote-name]
   p71

   例：git fetch origin
   只取数据到本地数据库,不融合

15 git pull
   p71

   取数据并融合

16 push [remote-name][branch-name]
   p72
   
   上推到远程仓库
   可以连同标签一起

   例：git push origin v1.5 一个标签
       git push origin --tags 所有标签


17 git remote rename <旧名> <新名> 
   p73
   把远程库改名（只是在本地的名）

18 git remote rm <名字>
   p74

  移删除远程仓库

19 git tag
   p74

   列出标签。可以加参数-l，后面跟一个字符串
   例：$ git tag -l "v1.8.5*"

   加参数-a是创建标签，而加-m是压制编辑器（否则弹出编辑器）
   
   例：$ git tag -a v1.4 -m "my version 1.4"

   建立轻量标签，git tag <标签名字>，不加任何其它参数

   后补标签： git tag -a v1.2 9fceb02 
   最后是部分校验和


20 git config --global alias.<别名> <字符串>
   例：
   git config --global alias.unstage 'reset HEAD --'
   以后：
   git unstage fileA
   相当于：
   git reset HEAD -- fileA






