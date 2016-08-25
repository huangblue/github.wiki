1 git init<br> 
  p43<br> 
  功能：将当前目录变成本地仓库，会建立一个.git子目录<br> 
  如果是空目录，这就够了，如果不是，原来有文件，需要执行下面的命令对文件进行跟踪<br> 
  $ git add *.c<br> 
  $ git add LICENSE<br> 
  $ git commit -m 'initial project version<br> 
  这里假定只跟踪.c文件<br> 
  这里又出现了两个命令，git add和git commit，在后面介绍<br> 

2 git clone<br> 
  p44<br> 
  语法:git clone <远程仓库网址> [本地仓库名字]<br> 
  可选项决定本地仓库名字，否则用远程仓库的名字<br> 

3 git status<br> 
  p46<br> 
  可以加一个参数-s显示简短信息<br> 
  等价于 --short<br> 
 

4 git add<br> 
  p47<br> 
  语法：git add <文件名><br> 


5 git diff<br> 
  p52<br> 
  不加参数，查看修改但没有staged的。<br> 
  比较的是工作区与暂存区的，看看暂存后都修改了什么。<br> 
  如果要比较暂存区与上次提交的内容，加 --staged<br> 
  即：git diff --staged<br> 
  staged可以用cached代替，意义一样。<br> 

6 git commit<br> 
  p54<br> 
  向本地数据库提交
  加参数 -v，会将diff显示在编辑器中。
  加参数 -m，编辑器不出现，后面的参数会作为提交信息。<br> 
  加参数 -a,前面不需要执行 git add<br> 

  参数--amend，可以将两次提交合并，算后面的。<br> 
  用在前面提交有遗漏。（p66）<br> 

7 git rm <br> 
  p56<br> 

  删除文件命令。<br> 
  注意与外部删除的区别。<br> 
  外部删除，是从工作目录删除。这个是从工作目录和暂存区删除。<br> 
  但是，如果之前有暂存(git add)，是可以通过git checkout恢复的。<br> 
  git rm这个命令，是将文件从暂存区抹去，当然它也从工作目录删除。<br> 
  系统保护的是：以前暂存过，又修改过，必须加-f。这种情况，
  如果之前没有提交，现在又从从工作区和暂存区删除，就很危险，无法恢复。<br> 
  可以理解git rm为从暂存区和工作目录删除。<br> 
  外部删除是从工作目录删除。<br> 
  如果已经commit了（就是在本地仓库了），再git rm会怎么样？<br> 
  测试过，不能用git checkout恢复。<br> 

  如果只从暂存区删除，在工作区保留，用参数 --cached<br> 

  总结：git rm命令从工作区和暂存区删除。如果暂存后有修改，则必须加-f。<br> 
        如果只从暂存区删除，加参数--cached.<br> 


8 git mv<br> 
  p58<br> 
   
  重命名文件。<br> 
  注意如果要用外部重命名命令，应该象下面这样作<br> 

  $ mv README.md README<br> 
  $ git rm README.md<br> 
  $ git add README<br> 

  因为外部命令只及于工作目录，这里要涉及到暂存区。<br> 


9 git log<br> 
  p59<br> 

  查看commit历史<br> 

 
10 git reset HEAD<br> 
   p67<br> 
   
   从暂存区取消（不改变工作区中的内容）<br> 
   就是取消git add命令的结果。
   [执行了<br> 
    git reset HEAD b.txt --hard<br> 
    没有成功，显示：<br> 
    fatal: Cannot do hard reset with paths.<br> 
    不知何意。书上未见使用--hard的例子]<br> 


11 git checkout<br> 
   p68<br> 

   跟文件参数，是丢弃对文件的修改。<br> 
   是对工作区文件的操作。<br> 
   例:<br> 
   git checkout -- b.txt<br> 
   文件名前的空格是必须的。<br> 

   git checkout -b [branchname] [tagname]<br> 
   创建一个新的分支，注意参数-b，是branch意思<br> 
   例：git checkout -b version2 v2.0.0<br> 

12 git remote<br> 
   p69<br> 
   
   可以加参数 -v<br> 

13 remote add <shortname> <url><br> 
   p70<br> 

14 git fetch [remote-name]<br> 
   p71<br> 

   例：git fetch origin<br> 
   只取数据到本地数据库,不融合<br> 

15 git pull<br> 
   p71<br> 

   取数据并融合<br> 

16 push [remote-name][branch-name]<br> 
   p72<br> 
   
   上推到远程仓库<br> 
   可以连同标签一起<br> 

   例：git push origin v1.5 一个标签<br> 
       git push origin --tags 所有标签<br> 


17 git remote rename <旧名> <新名> <br> 
   p73<br> 
   把远程库改名（只是在本地的名）<br> 

18 git remote rm <名字><br> 
   p74<br> 

  移删除远程仓库<br> 

19 git tag<br> 
   p74<br> 

   列出标签。可以加参数-l，后面跟一个字符串<br> 
   例：$ git tag -l "v1.8.5*"<br> 

   加参数-a是创建标签，而加-m是压制编辑器（否则弹出编辑器）<br> 
   
   例：$ git tag -a v1.4 -m "my version 1.4"<br> 

   建立轻量标签，git tag <标签名字>，不加任何其它参数<br> 

   后补标签： git tag -a v1.2 9fceb02 <br> 
   最后是部分校验和


20 git config --global alias.<别名> <字符串><br> 
   例：<br> 
   git config --global alias.unstage 'reset HEAD --'<br> 
   以后：<br> 
   git unstage fileA<br> 
   相当于：<br> 
   git reset HEAD -- fileA<br> 






