
C:\Users\gr\IdeaProjects\PDFExtractor>git init
Initialized empty Git repository in C:/Users/gr/IdeaProjects/PDFExtractor/.git/

C:\Users\gr\IdeaProjects\PDFExtractor>git remote add origin https://github.com/zhongguogu/PDFExtractor.git

C:\Users\gr\IdeaProjects\PDFExtractor>git push -u origin master
error: src refspec master does not match any
error: failed to push some refs to 'https://github.com/zhongguogu/PDFExtractor.git'

C:\Users\gr\IdeaProjects\PDFExtractor>git push -u origin master
error: src refspec master does not match any
error: failed to push some refs to 'https://github.com/zhongguogu/PDFExtractor.git'

C:\Users\gr\IdeaProjects\PDFExtractor>pwd
'pwd' 不是内部或外部命令，也不是可运行的程序
或批处理文件。

C:\Users\gr\IdeaProjects\PDFExtractor>git add .
warning: LF will be replaced by CRLF in pom.xml.
The file will have its original line endings in your working directory

C:\Users\gr\IdeaProjects\PDFExtractor>git commit -m "first commit"

*** Please tell me who you are.

Run

  git config --global user.email "you@example.com"
  git config --global user.name "Your Name"

to set your account's default identity.
Omit --global to set the identity only in this repository.

fatal: unable to auto-detect email address (got 'gr@DESKTOP-P44CM2K.(none)')

C:\Users\gr\IdeaProjects\PDFExtractor>git config --global user.email zhongguogu@gmail.com

C:\Users\gr\IdeaProjects\PDFExtractor>git config --global user.name zhongguogu

C:\Users\gr\IdeaProjects\PDFExtractor>git commit -m "first commit"
[master (root-commit) e82c822] first commit
 7 files changed, 75 insertions(+)
 create mode 100644 .idea/.gitignore
 create mode 100644 .idea/compiler.xml
 create mode 100644 .idea/jarRepositories.xml
 create mode 100644 .idea/misc.xml
 create mode 100644 .idea/vcs.xml
 create mode 100644 PDFExtractor.iml
 create mode 100644 pom.xml

C:\Users\gr\IdeaProjects\PDFExtractor>git push -u origin master
fatal: HttpRequestException encountered.
   发送请求时出错。
Username for 'https://github.com': zhongguogu@gmail.com
Password for 'https://zhongguogu@gmail.com@github.com':
To https://github.com/zhongguogu/PDFExtractor.git
 ! [rejected]        master -> master (fetch first)
error: failed to push some refs to 'https://github.com/zhongguogu/PDFExtractor.git'
hint: Updates were rejected because the remote contains work that you do
hint: not have locally. This is usually caused by another repository pushing
hint: to the same ref. You may want to first integrate the remote changes
hint: (e.g., 'git pull ...') before pushing again.
hint: See the 'Note about fast-forwards' in 'git push --help' for details.

C:\Users\gr\IdeaProjects\PDFExtractor>git pull
fatal: HttpRequestException encountered.
   发送请求时出错。
Username for 'https://github.com':
C:\Users\gr\IdeaProjects\PDFExtractor>git config --global credential.helper store

C:\Users\gr\IdeaProjects\PDFExtractor>git pull
warning: no common commits
remote: Enumerating objects: 5, done.
remote: Counting objects: 100% (5/5), done.
remote: Compressing objects: 100% (4/4), done.
remote: Total 5 (delta 0), reused 0 (delta 0), pack-reused 0
Unpacking objects: 100% (5/5), 4.71 KiB | 89.00 KiB/s, done.
From https://github.com/zhongguogu/PDFExtractor
 * [new branch]      master     -> origin/master
There is no tracking information for the current branch.
Please specify which branch you want to merge with.
See git-pull(1) for details.

    git pull <remote> <branch>

If you wish to set tracking information for this branch you can do so with:

    git branch --set-upstream-to=origin/<branch> master


C:\Users\gr\IdeaProjects\PDFExtractor>git push -u origin master
To https://github.com/zhongguogu/PDFExtractor.git
 ! [rejected]        master -> master (non-fast-forward)
error: failed to push some refs to 'https://github.com/zhongguogu/PDFExtractor.git'
hint: Updates were rejected because the tip of your current branch is behind
hint: its remote counterpart. Integrate the remote changes (e.g.
hint: 'git pull ...') before pushing again.
hint: See the 'Note about fast-forwards' in 'git push --help' for details.

C:\Users\gr\IdeaProjects\PDFExtractor>git push -u origin master -f
Enumerating objects: 10, done.
Counting objects: 100% (10/10), done.
Delta compression using up to 4 threads
Compressing objects: 100% (10/10), done.
Writing objects: 100% (10/10), 1.84 KiB | 629.00 KiB/s, done.
Total 10 (delta 0), reused 0 (delta 0)
To https://github.com/zhongguogu/PDFExtractor.git
 + dbac6a4...e82c822 master -> master (forced update)
Branch 'master' set up to track remote branch 'master' from 'origin'.

C:\Users\gr\IdeaProjects\PDFExtractor>
