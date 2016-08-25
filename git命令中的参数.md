一、-

-a
 a是add之略。
 表示跳过git add

用在：
(1) git commit
    git commit -a
    相当于执行了两个命令 git add和git commit
(2) git tag
    加-a是创建标签，也合add之意
     git tag -a v1.4 -m "my version 1.4"


-b
 b是branch之略

用在：
(1)git checkout 
 例：git checkout -b [branchname] [tagname]
     创建一个新的分支

-l
 l是list之略

用在：
(1)git tag
  例：git tag -l "v1.8.5*"
  会列出所有v1.8.5开始的标签



-m
 可能move之意
用在：
(1) git commit
    表示不弹出编辑器

(2) git tag
    与-a一起用，在创建标签时，压制编辑器
    例：git tag -a v1.4 -m "my version 1.4"

-s

  意思是short

用在：
(1)git status
   例：git status -s
   以简要的方式显示状态 






-v
 可能是visual之略

用在
(1) git commit
    加了-v，会显示diff信息出来，就是改了什么。
    是提交的暂存区与上次提交信息的差别
(2) git remote
    加了-v会显示远程仓库的网址
    例：git remote -v
    origin https://github.com/schacon/ticgit (fetch)
    origin https://github.com/schacon/ticgit (push)
 




二、--

--amend
字面意思修改

用在：
(1) git commit
    修改前面的提交，以这次提交的信息为准。
    如果前面提交有遗漏，则再提交遗漏部分，以后一次提交的信息为准。

--cached

用在：
(1)git diff
   同--staged
(2)git rm
   文件排除出跟踪系统，但不从工作目录中删除
   例：git rm --cached README

--global 
  全局

用在：
（1）git config
     例：git config --global alias.<别名> <字符串>


--hard

用在
(1) git reset
    说是加了这个参数很危险，未见举例




--staged
指暂存区

用在

(1) git diff
 命令不加参数，比较修改后的文件与上次存入暂存区的内容。
 加--staged,比较暂存区与上次提交的内容



