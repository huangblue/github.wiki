1 git checkout -- <文件><br>

  丢弃对在工作区对文件的修改<br>
  例：git checkout -- b.txt<br>

2 git checkout <分支名><br>

  转换到指定分支<br>
  就是使HEAD指向这个分支<br>

3 git checkout -b <分支名><br>

  建立一个新的分支，并指向它。<br>
  例：git checkout -b iss53<br>
  它相当于下面两个命令：<br>
      git branch iss53<br>
      git checkout iss53<br>
