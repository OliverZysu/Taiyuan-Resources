# Git 教程

## Git 基本原理：先理解，再操作

### Git 解决什么问题？

假设你写了一份文档，改了又改，最终文件夹变成了：

```Plain Text
论文.docx
论文_修改版.docx
论文_最终版.docx
论文_最终版2.docx
论文_打死不改版.docx
```

手动管理版本的问题：

- 不知道哪个是真正的最终版

- 改了什么内容记不清了

- 多人合作时互相覆盖

Git 是一个分布式版本控制系统，它做的事很简单：记录文件的每一次变化，让你随时可以回到过去。

---

### Git 的三个"区域"（最重要的概念）

理解 Git 的核心，就是理解三个区域之间的关系：

```Plain Text
┌──────────┐    git add    ┌──────────┐   git commit   ┌──────────┐
 │          │  ───────────→  │          │  ───────────→  │          │
 │ 工作区   │                │ 暂存区   │                │ 本地仓库 │
 │ Working  │                │ Staging  │                │ 本地仓库 │
 │ Directory│                │  Area    │                │ Local    │
 │          │  ←───────────  │          │  ←───────────  │  Repo    │
 └──────────┘   checkout     └──────────┘    reset       └──────────┘
```

关键理解：你修改文件后，文件还在工作区；`git add` 把它放入暂存区；`git commit` 才真正写入版本历史。如果忘记 `git add`，文件永远不会被 Git 追踪。

---

### 仓库到底是什么？

一个 Git 仓库 = 你的所有文件 \+ 一个隐藏的 `.git` 文件夹。

`.git` 文件夹里存储了：

- 所有版本的完整快照（不是差异，是完整文件！）

- 分支信息、标签、配置

- 暂存区的内容

删除 `.git` 文件夹 = 删除所有版本历史，变回普通文件夹。

---

### Commit：版本历史的基本单位

每当你执行 `git commit`，Git 会做三件事：

```Plain Text
commit f3a2b1c
├── 作者：张三
├── 时间：2026-07-27 14:30:00
├── 信息："first commit"
├── 文件快照：所有被追踪文件的完整内容
└── 父提交：指向上一个 commit 的指针
```

Git 记录的是快照（snapshot），不是差异（diff）。

打个比方：

- 差异模式（其他版本控制工具）：只记录"第 3 行把 A 改成 B"

- 快照模式（Git）：每次 commit 都保存一份完整的文件副本

快照的好处：回退到任何版本都很快，不需要从头"播放"所有差异。

---

### 提交链：一条不可篡改的时间线

每次 commit 都记录自己的"父亲"是谁：

```Plain Text
A  ←──  B  ←──  C  ←──  D
       (A的子)  (B的子)  (当前)
```

- 每个 commit 有一个独一无二的 ID（SHA\-1 哈希），如 `f3a2b1c...`

- 这条链是单向的——每个 commit 只知道自己的父亲，不知道自己的儿子

- 如果你篡改中间的 B，那么 B 的哈希会变，C 和 D 的"父指针"全都会断掉

这就是 Git 数据不可篡改的根本原因。

---

### 分支：一个指向 commit 的指针

分支不是一条独立的代码线。分支只是一个指向某个 commit 的标签。

```Plain Text
main (指针)
                          ↓
A  ←──  B  ←──  C  ←──  D
```

创建新分支 `dev`，只是新建了一个指针：

```Plain Text
main
                          ↓
A  ←──  B  ←──  C  ←──  D
                          ↑
                         dev
```

现在在 `dev` 上提交一次：

```Plain Text
main
                          ↓
A  ←──  B  ←──  C  ←──  D  ←──  E
                                  ↑
                                 dev
```

核心理解：

- `main` 还在 D，`dev` 走到了 E

- 分支就是"书签"，标记你在版本历史中的位置

- `git checkout dev` = 把书签翻到 `dev` 那一页

- `git merge` = 把两条线上的改动合并到一起

---

### HEAD：你在哪

HEAD 是一个特殊指针，指向你当前所在的位置（通常是某个分支的最新 commit）。

```Plain Text
main  ←── HEAD
                          ↓
A  ←──  B  ←──  C  ←──  D
```

当你 `git checkout dev`，HEAD 就移动到 dev：

```Plain Text
main
                          ↓
A  ←──  B  ←──  C  ←──  D
                          ↑
                         dev  ←── HEAD
```

当你做新的 commit，HEAD 所在的分支就会前进。

---

### 远程仓库：本地和远程的对话

```Plain Text
┌─────────────┐                    ┌─────────────┐
│  你的电脑   │   git push  ───→   │  GitHub /   │
│  (本地仓库) │   ←─── git pull    │  CNB / Gitee│
│             │   ←─── git fetch   │  (远程仓库) │
└─────────────┘                    └─────────────┘
```

关键理解：Git 是分布式的——你的本地仓库和远程仓库是平等的，各自都有一份完整的版本历史。`push` 和 `pull` 只是让它们保持同步。

---

### 一张图总结所有概念

```Plain Text
git clone
    ↓
┌──────────────────────────────────────────────────┐
│  本地                                            │
│                                                  │
│  工作区         暂存区          本地仓库         │
│  ┌─────┐  add  ┌─────┐ commit  ┌──────────┐     │
│  │文件们│ ───→ │购物车│ ─────→ │版本历史   │     │
│  │     │      │     │        │A←B←C←D←E │     │
│  └─────┘      └─────┘        │  ↑ main   │     │
│                               └──────────┘     │
│                                    │            │
│                              push  │  pull      │
└────────────────────────────────────┼────────────┘
                                     │
                              ┌──────┴──────┐
                              │  远程仓库    │
                              │  (origin)   │
                              │ A←B←C←D←E  │
                              └─────────────┘
```

---



## **一、Git 推送教程（首次提交）**



### **第一步：确认当前状态**



```Bash
git status
```



你应该看到 `位于分支 main` 且 `尚无提交`。



### **第二步：创建或添加文件**



如果你还没有文件，可以先创建一个：



```Bash
echo "# My Project" > README.md
```



### **第三步：添加到暂存区**



```Bash
git add .
```



`.` 表示添加当前目录下所有文件。也可以指定具体文件，如 `git add README.md`。



### **第四步：提交（创建第一个 commit）**



```Bash
git commit -m "first commit"
```



`-m` 后面是提交信息，描述这次做了什么改动。



### **第五步：推送到远程仓库**



```Bash
git push -u origin main
```



`-u` 会将 `origin/main` 设为默认上游分支，之后只需敲 `git push` 即可。



## **二、克隆远程仓库（拉取整个项目到本地）**



当远程仓库已经存在，你想把它下载到本地时使用：



```Bash
git clone <远程仓库地址>
```



示例：



```Bash
git clone https://github.com/username/repo.git
```



克隆后会自动进入项目目录，并默认关联远程仓库名为 `origin`。



## **三、Git 拉取教程（同步远程最新代码）**



当远程仓库有了新提交，你需要把最新内容同步到本地时使用 `pull`。



### **方式一：\`git pull\`（推荐，最常用）**



```Bash
git pull
```



`git pull` 实际上是两步操作的组合：



1. `git fetch` —— 把远程的最新提交下载到本地

2. `git merge` —— 把下载的内容合并到当前分支

### **方式二：\`git fetch\` \+ \`git merge\`（分步执行，更安全）**



```Bash
git fetch origin
git merge origin/main
```



> 什么时候用分步？当你不确定远程改动是否会和你本地冲突时，可以先 `fetch` 看看，再决定是否合并。
> 
> 



### **拉取指定分支**



```Bash
git pull origin dev
```



把远程 `dev` 分支的最新内容拉取并合并到当前分支。



## **四、查看信息类指令**



### **查看当前状态（最常用）**



```Bash
git status
```



### **查看提交历史**



```Bash
git log
```



简洁模式（一行显示一条）：



```Bash
git log --oneline
```



图形化显示分支合并关系：



```Bash
git log --oneline --graph --all
```



### **查看远程仓库地址**



```Bash
git remote -v
```



### **查看所有分支**



```Bash
git branch          # 查看本地分支
git branch -a       # 查看本地 + 远程所有分支
```



### **查看文件差异**



```Bash
git diff            # 工作区 vs 暂存区
git diff --staged   # 暂存区 vs 最新提交
```

## **五、分支操作**



### **创建分支**



```Bash
git branch dev
```



### **切换分支**



```Bash
git checkout dev
```



### **创建并切换分支（一步完成）**



```Bash
git checkout -b dev
```



### **合并分支**



先切回主分支：



```Bash
git checkout main
```



再把 `dev` 合并进来：



```Bash
git merge dev
```



### **删除分支**



```Bash
git branch -d dev          # 删除已合并的分支
git branch -D dev          # 强制删除（未合并也能删）
```

## **六、撤销与回退**



> ⚠️ 以下操作会修改历史或丢弃改动，使用前请确认。
> 
> 



### **撤销工作区的修改**



```Bash
git checkout -- README.md
```



### **取消暂存（从暂存区撤回到工作区）**



```Bash
git restore --staged README.md
```



### **回退到某个提交（保留改动）**



```Bash
git reset <commit-id>
```



### **回退到某个提交（丢弃所有改动）**



```Bash
git reset --hard <commit-id>
```



### **修改最新一次提交信息**



```Bash
git commit --amend -m "新的提交信息"
```

## **七、远程仓库操作**



### **添加远程仓库**



```Bash
git remote add origin https://github.com/username/repo.git
```



### **推送到远程**



```Bash
git push                  # 推送到默认上游
git push origin main      # 推送到 origin 的 main 分支
git push -u origin main   # 首次推送，并设置默认上游
```



### **删除远程分支**



```Bash
git push origin --delete dev
```

## **八、常用组合速查**



|场景|指令|
|---|---|
|开始一个新功能|`git checkout -b feature/login`|
|提交改动|`git add .` → `git commit -m "说明"`|
|同步远程最新代码|`git pull`|
|推送本地提交|`git push`|
|合并功能到主分支|`git checkout main` → `git merge feature/login`|
|查看历史|`git log --oneline --graph --all`|
|撤销未暂存的修改|`git checkout -- 文件名`|

