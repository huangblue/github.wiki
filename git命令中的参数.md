一、-<br>

-a<br>
 a是add之略。<br>
 表示跳过git add<br>

用在：<br>
(1) git commit<br>
    git commit -a<br>
    相当于执行了两个命令 git add和git commit<br>
(2) git tag<br>
    加-a是创建标签，也合add之意<br>
     git tag -a v1.4 -m "my version 1.4"<br>


-b<br>
 b是branch之略<br>

用在：<br>
(1)git checkout<br> 
 例：git checkout -b [branchname] [tagname]<br>
     创建一个新的分支<br>

-l<br>
 l是list之略<br>

用在：<br>
(1)git tag<br>
  例：git tag -l "v1.8.5*"<br>
  会列出所有v1.8.5开始的标签<br>



-m<br>
 可能move之意<br>
用在：<br>
(1) git commit<br>
    表示不弹出编辑器<br>

(2) git tag
    与-a一起用，在创建标签时，压制编辑器<br>
    例：git tag -a v1.4 -m "my version 1.4"<br>

-s<br>

  意思是short<br>

用在：<br>
(1)git status<br>
   例：git status -s<br>
   以简要的方式显示状态 <br>






-v<br>
 可能是visual之略<br>

用在<br>
(1) git commit<br>
    加了-v，会显示diff信息出来，就是改了什么。<br>
    是提交的暂存区与上次提交信息的差别<br>
(2) git remote<br>
    加了-v会显示远程仓库的网址<br>
    例：git remote -v<br>
    origin https://github.com/schacon/ticgit (fetch)<br>
    origin https://github.com/schacon/ticgit (push)<br>
 




二、--<br>

--amend<br>
字面意思修改<br>

用在：<br>
(1) git commit<br>
    修改前面的提交，以这次提交的信息为准。<br>
    如果前面提交有遗漏，则再提交遗漏部分，以后一次提交的信息为准。<br>

--cached<br>

用在：<br>
(1)git diff<br>
   同--staged<br>
(2)git rm
   文件排除出跟踪系统，但不从工作目录中删除<br>
   例：git rm --cached README<br>

--global <br>
  全局<br>

用在：<br>
（1）git config<br>
     例：git config --global alias.<别名> <字符串><br>


--hard<br>

用在<br>
(1) git reset<br>
    说是加了这个参数很危险，未见举例<br>




--staged<br>
指暂存区<br>

用在<br>

(1) git diff<br>
 命令不加参数，比较修改后的文件与上次存入暂存区的内容。<br>
 加--staged,比较暂存区与上次提交的内容<br>



