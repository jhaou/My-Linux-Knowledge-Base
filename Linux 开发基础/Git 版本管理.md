### 1.Git 基本概念
Git 是一个分布式版本控制系统，用于记录文件修改、管理历史版本、分支开发和多人协作。
![[Pasted image 20261211172544.png]]
### 2.初始化与配置
```git
git config --global user.name "Wu"         # 设置用户名
git config --global user.email "邮箱"      # 设置邮箱
git init -b main                          # 初始化本地仓库
git clone <url>                           # 克隆远程仓库
```
### 3.版本管理
```git
git status                   # 查看文件状态
git add main.c               # 暂存指定文件
git add .                    # 暂存当前目录下的改动
git commit -m "描述信息"      # 提交暂存区内容
git log                      # 查看提交历史
git log --oneline            # 简洁查看提交历史
git diff                     # 比较工作区与暂存区
git diff --staged            # 比较暂存区与当前提交
```
### 4.分支管理
分支（Branch）本质上是指向某次提交的可移动指针，HEAD 通常指向当前分支。
```git
git branch                   # 查看分支
git branch dev               # 创建分支
git switch dev               # 切换分支
git switch -c dev            # 创建并切换分支
git merge dev                # 将dev合并到当前分支
git branch -d dev            # 删除已合并的分支
```
### 5.远程仓库管理
```git
git remote add origin <url>  # 关联远程仓库
git remote -v                # 查看远程仓库
git push -u origin main      # 首次推送并建立跟踪关系
git push                     # 推送本地提交
git fetch                    # 获取远程更新，不整合
git pull                     # 获取并整合远程更新
```
### 6.撤销与版本回退
```git
git restore main.c           # 撤销文件未暂存的修改
git restore --staged main.c  # 取消暂存，保留修改

git reset --soft HEAD~1      # 回退版本，保留暂存区和工作区
git reset --mixed HEAD~1     # 回退版本和暂存区
git reset --hard HEAD~1      # 回退版本、暂存区和工作区

git revert <commit-id>       # 创建反向提交，抵消指定提交
```
### 7.忽略文件
在项目根目录创建 .gitignore，指定不需要跟踪的文件，常常把一些调试信息或者一些中间文件给写进去，尽可能精简上传的代码版本。
```gitignore
build/
*.o
*.elf
*.bin
*.log
.env
```
对于已经被跟踪的文件：
```
git rm --cached main.o       # 取消跟踪，保留实际文件
```
### 8.临时保存修改
当代码尚未完成，但需要临时切换分支时：
```
git stash -u                 # 临时保存修改，包括未跟踪文件
git stash list               # 查看临时保存记录
git stash pop                # 恢复并移除最近一次暂存记录
```