---
title: missing-semester——command-line practise
date: 2026-05-19 00:28:35
tags:  
  - command-line
  - missing semester
categories:
  - 学习笔记
description: 命令行，强大的工具
---
# 练习

## 参数与 Globs

<div class="q-box-badge" data-title="Q1">

你可能见过像 `cmd --flag -- --notaflag` 这样的命令。这里的 `--` 是一个特殊参数，它告诉程序后面不要再继续解析选项（flag）了。也就是说，-- 后面的所有内容都会被当作位置参数（positional argument）。这有什么用？试着运行 `touch -- -myfile`，然后在不使用 -- 的情况下把它删掉。

</div>

* -- 的作用：
  强制终止选项解析，后面所有内容都被当作普通的位置参数（文件名）

运行 `touch -- -myfile` ,创建了 `-myfile` 文件：
![alt text](/img/企业微信截图_17792025828384.png)

用命令 `rm ./-myfile` 删除文件
![alt text](/img/9738497fd76831fdb89cad82e6cccafa.png)

* 为什么不能直接 rm -myfile？
  因为 rm 会把 -m 当成自己的选项（-m 是 rm 的一个参数），而不是文件名的一部分
* 用 ./-myfile 的原理：
  加上相对路径前缀 ./ 后，整个字符串变成了一个路径，rm 就不会再把开头的 - 解析为选项了

<div class="q-box-badge" data-title="Q2">

阅读 man ls，写出一个 ls 命令，让它按下面的方式列出文件：
包含所有文件，包括隐藏文件
文件大小以易读格式显示（例如 454M，而不是 454279954）
按最近修改时间排序
输出带颜色
示例输出大概像这样：

```bash
 -rw-r--r--   1 user group 1.1M Jan 14 09:53 baz
 drwxr-xr-x   5 user group  160 Jan 14 09:53 .
 -rw-r--r--   1 user group  514 Jan 14 06:42 bar
 -rw-r--r--   1 user group 106M Jan 13 12:12 foo
 drwx------+ 47 user group 1.5K Jan 12 18:08 ..
```

</div>

用命令 `ls -laht --color=auto` :
![](/img/655649cba34c93152bff1f68e70837a8.png)


| 参数           | 作用                                               | 对应题目要求       |
| -------------- | -------------------------------------------------- | ------------------ |
| `-l`           | 以长列表格式显示（包含权限、所有者、大小、时间等） | 匹配示例输出格式   |
| `-a`           | 显示所有文件，包括以`.`开头的隐藏文件              | 包含所有文件       |
| `-h`           | human-readable，将文件大小转换为易读格式（K/M/G）  | 易读格式显示大小   |
| `-t`           | 按文件最近修改时间排序，最新的排在最前面           | 按最近修改时间排序 |
| `--color=auto` | 自动根据终端支持输出彩色结果                       | 输出带颜色         |

<div class="q-box-badge" data-title="Q3">

进程替换 `<(command)` 可以让你把一个命令的输出当成文件来用。试着配合 `diff` 和进程替换，比较 `printenv` 与 `export` 的输出。它们为什么不一样？（提示：可以试试 `diff <(printenv | sort) <(export | sort)）`

</div>

先尝试命令 `diff <(printenv | sort) <(export | sort)）` ,看到（节选）：

![alt text](/img/393bedc3b75fac7351fb42f2296f6926-1.png)

![alt text](/img/3b66464586ba337ea3e3e4fcb9ba14d5.png)

不同点:

* 输出格式不同:
  `printenv`：纯环境变量输出，格式为 `VAR=value`
  `export：Shell` 内置命令，输出格式为 `declare -x VAR="value"`（带引号和 `declare -x` 前缀）
* 内容范围不同
  `printenv`：只打印环境变量（也就是被导出到子进程的变量）
  `export`：打印所有被标记为导出的变量 + 被导出的 Shell 函数
  如果 Shell 里定义了导出的函数（比如export -f myfunc），export会显示这些函数，而printenv完全不会显示
* 特殊变量差异
  有些变量是 `Shell` 内部的，没有被导出，`printenv` 不会显示
  `export` 会显示所有被 `export` 命令标记过的内容，包括变量和函数

## 环境变量

<div class="q-box-badge" data-title="Q1">

写两个 `bash` 函数 `marco` 和 `polo`，行为如下：每次执行 `marco` 时，都要以某种方式保存当前工作目录；之后无论你切到哪个目录，只要执行 `polo`，它都应该把你 `cd` 回执行 `marco` 时所在的目录。为了方便调试，你可以把代码写进 `marco.sh`，然后通过执行 `source marco.sh` 把这些定义重新加载到当前 `shell`。

</div>

用脚本：

```bash
# marco.sh 完整代码
# 定义全局变量，用来保存执行 marco 时的目录
MARCO_SAVED_DIR=""

# 定义 marco 函数：保存当前工作目录
marco() {
    # pwd 命令获取当前所在的绝对路径，保存到全局变量里
    MARCO_SAVED_DIR=$(pwd)
    # 打印提示信息，方便调试，确认目录已经保存
    echo "已保存当前目录: $MARCO_SAVED_DIR"
}

# 定义 polo 函数：cd 回之前保存的目录
polo() {
    # 先检查：有没有保存过目录（防止没执行 marco 就直接跑 polo）
    if [ -z "$MARCO_SAVED_DIR" ]; then
        echo "错误：你还没执行 marco 保存目录！"
        return 1
    fi

    # 再检查：保存的目录是否真的存在（防止目录被删了）
    if [ ! -d "$MARCO_SAVED_DIR" ]; then
        echo "错误：保存的目录 $MARCO_SAVED_DIR 不存在了！"
        return 1
    fi

    # 切换回保存的目录
    cd "$MARCO_SAVED_DIR"
    # 打印提示，确认成功
    echo "已切换回目录: $MARCO_SAVED_DIR"
}
```

用命令 `source marco.sh` 加载函数到当前 Shell

* 原理
  source 命令会把脚本里的函数、变量，直接加载到当前正在用的 Shell 里，而不是开一个新的 Shell 执行脚本，这样函数才能在当前终端直接用。

脚本解释：

* `MARCO_SAVED_DIR=""`: 这是一个全局 `Shell` 变量，在函数外面定义，所以 `marco` 和 `polo` 两个函数都能访问、修改它。专门用来存执行 `marco` 时的当前目录路径。
* `if [ -z "$MARCO_SAVED_DIR" ]`：`-z` 是 `Shell` 测试符，判断变量是否为空。防止没执行 `marco` 就直接跑 `polo`，导致报错。
* `if [ ! -d "$MARCO_SAVED_DIR" ]`：`-d` 是判断路径是否是一个存在的目录。防止你保存目录之后，把目录删了，导致 `cd` 失败。

测试：
![](/img/736b66ebfdcab7424cc48c6f86a92856.png)

## 返回码

<div class="q-box-badge" data-title="Q1">

假设你有一个很少失败的命令。为了调试它，你需要把它的输出保存下来，但等到一次失败运行可能会很耗时。写一个 bash 脚本，不断运行下面这个脚本直到它失败为止，并把标准输出和标准错误分别保存到文件里，最后把结果打印出来。如果你还能顺便报告它运行了多少次才失败，就加分。

```bash
#!/usr/bin/env bash

 n=$(( RANDOM % 100 ))

 if [[ n -eq 42 ]]; then
    echo "Something went wrong"
    >&2 echo "The error was using magic numbers"
    exit 1
 fi

 echo "Everything went according to plan"
```

</div>

先将题目脚本存起来命名为 `rare_failure.sh` ,再写脚本：

```bash
#!/usr/bin/env bash

# 初始化计数器，记录运行次数
count=0

# 循环：不断运行脚本，直到它失败（退出码 != 0）
while true; do
   # 计数器+1
   count=$((count + 1))

   # 运行目标脚本，标准输出存到 stdout.log，标准错误存到 stderr.log
   ./rare_failure.sh > stdout.log 2> stderr.log

   # 检查上一条命令的退出码
   # $? = 0 代表成功，$? != 0 代表失败
   if [ $? -ne 0 ]; then
       echo "脚本失败了！"
       echo "总共运行了 $count 次才失败"
       echo "==================== 标准输出 ===================="
       cat stdout.log
       echo "==================== 标准错误 ===================="
       cat stderr.log
       # 跳出循环
       break
   fi
done
```

加权限之后运行脚本：
![alt text](/img/26e261cea96fdc362aa12eef1d6f52b3.png)

* `if [[ n -eq 42 ]]`: 当随机数刚好等于 42 时，进入失败分支
* `exit 1`：以退出码 1 退出，代表脚本运行失败
* `$?`：是上一条命令的退出码
* `-ne 0`：`not equal`,就是判断脚本是否失败

## 信号与任务控制

<div class="q-box-badge" data-title="Q1">

在终端里启动一个 sleep 10000 任务，用 Ctrl-Z 把它挂起，再用 bg 让它继续在后台运行。然后使用 pgrep 找到它的 pid，再用 pkill 把它杀掉，整个过程都不要手动输入这个 pid。（提示：试试 -af 参数）

</div>

用命令 `pgrep -af "sleep 10000"` 找到pid，用 `pkill -f "sleep 10000"` 来杀掉：
![alt text](/img/6ba83629ddcc2d01c3b2b6003518580d.png)

原理：


| 命令 / 操作        | 核心作用                                                          |
| ------------------ | ----------------------------------------------------------------- |
| `Ctrl+Z`           | 向前台进程发送`SIGTSTP`信号，**暂停进程**，将其转入挂起状态       |
| `bg [任务号]`      | 将挂起的任务转入**后台继续运行**，等价于发送`SIGCONT`信号恢复进程 |
| `pgrep -af "命令"` | 按完整命令行匹配查找进程，返回 PID，避免手动输入 PID              |
| `pkill -f "命令"`  | 按完整命令行匹配杀死进程，全程无需手动输入 PID                    |

<div class="q-box-badge" data-title="Q2">

假设你不想在某个进程完成之前启动另一个进程，你会怎么做？在这个练习里，限制条件始终是 sleep 60 &。一种实现方式是使用 wait 命令。试着启动这个 sleep，然后让一个 ls 等到后台进程结束后再执行。

不过，如果我们是在另一个 bash 会话里启动的，这个策略就失效了，因为 wait 只对当前 shell 的子进程有效。讲义里还没提到的一点是：kill 命令成功时退出状态为 0，失败时则非 0。kill -0 不会真的发送信号，但如果进程不存在，它会返回非 0。写一个叫 pidwait 的 bash 函数，接收一个 pid，并一直等待到该进程结束。你应该用 sleep 来避免空转浪费 CPU。

</div>

用命令 `wait $! && ls` :
![alt text](/img/4dea5345e5394dde5fab773311281935.png)

* `$!`：Shell 特殊变量，代表上一个后台进程的 PID
* `wait $!`：等待 PID 为 $! 的进程执行完成
* `&&`：只有前面的 wait 执行成功（进程结束），才会执行后面的 ls。执行后，终端会卡住 60 秒，等 `sleep 60` 结束后，才会执行 `ls` 列出文件。

接下来进阶，写入脚本pidwait：

```bash
#!/usr/bin/env bash

# 定义 pidwait 函数：接收 PID，一直等待到进程结束
pidwait() {
    # 检查是否传入了 PID 参数
    if [ $# -ne 1 ]; then
        echo "用法: pidwait <PID>"
        return 1
    fi

    local pid="$1"
    echo "正在等待进程 $pid 结束..."

    # 循环：只要进程存在，就等待
    while true; do
        # kill -0 PID 不会发送信号，仅检查进程是否存在
        # 进程存在 → 退出码 0；进程不存在 → 退出码 非0
        if ! kill -0 "$pid" 2>/dev/null; then
            echo "进程 $pid 已结束"
            break
        fi

        # 等待 1 秒，避免空转浪费 CPU
        sleep 1
    done
}
```

* `wait`：Shell 内置命令，只能等待当前 Shell 的子进程，跨 Shell 会话时失效。

**常用任务控制命令速查**


| 命令           | 作用                                |
| -------------- | ----------------------------------- |
| `jobs`         | 查看当前 Shell 的所有任务           |
| `bg %1`        | 把任务号为 1 的挂起任务转入后台运行 |
| `fg %1`        | 把后台 / 挂起的任务转回前台运行     |
| `kill %1`      | 杀死任务号为 1 的任务               |
| `nohup 命令 &` | 让进程在关闭终端后依然继续运行      |

验证脚本：
![alt text](/img/8cac105b9dbcf88fc97da345e3dad7da.png)

![alt text](/img/90342131aaa8cdd8af5abda85d8f7738.png)

## 文件与权限

<div class="q-box-badge" data-title="Q1">

（进阶）写一个命令或脚本，递归找出某个目录中最近修改过的文件。更一般一点，你能不能按“最近修改时间”列出所有文件？

</div>

用脚本：
```bash
#!/usr/bin/env bash

# 检查是否传入了目录参数
if [ $# -ne 1 ]; then
    echo "用法: $0 <目标目录>"
    exit 1
fi

TARGET_DIR="$1"

# 检查目录是否存在
if [ ! -d "$TARGET_DIR" ]; then
    echo "错误：目录 $TARGET_DIR 不存在！"
    exit 1
fi

echo "正在递归扫描目录 $TARGET_DIR 中..."
echo "按最近修改时间排序的所有文件（最新的在最上面）："
echo "=================================================="

# 核心逻辑：递归查找 + 格式化输出 + 按修改时间排序
find "$TARGET_DIR" -type f -printf "%T@ %Tc %p\n" | sort -nr | while read -r timestamp time_str file_path; do
    echo "$time_str → $file_path"
done

# 单独输出最近修改的文件
echo -e "\n最近修改的文件："
find "$TARGET_DIR" -type f -printf "%T@ %Tc %p\n" | sort -nr | head -n 1 | while read -r timestamp time_str file_path; do
    echo "$time_str → $file_path"
done
```
* `find "$TARGET_DIR" -type f`：递归查找目录里所有文件（不包含文件夹）
* `-printf "%T@ %Tc %p\n"`：
    * `%T@` → 修改时间（时间戳，用来排序）
    * `%Tc` → 人类能看懂的时间格式
    * `%p` → 文件路径
* `| sort -nr`
    * `sort -n` → 按数字排序
    * `sort -r` → 倒序（最新的在最上面）
* `while read -r timestamp time_str file_path`:
    * 一行一行读取结果，分成 3 个变量：时间戳、时间字符串、文件路径
* `head -n 1`：只要排序后的第一行（最新的文件）

测试：
![alt text](/img/6c8ec9d2e4ded7e38cf4e6f774c9826b.png)

## 终端复用器

<div class="q-box-badge" data-title="Q1">

跟着这篇 tmux 教程 先上手，然后再按照 这些 步骤 学习一些基础定制。

</div>

首先先看博客 `https://hamvocke.com/blog/a-quick-and-easy-guide-to-tmux/` 跟着大佬认识并且上手了一下tmux。

All commands in tmux are triggered by a prefix key followed by a command key (all you weirdos out there will feel right at home).

常见指令：
* `C-b`：`Ctrl-b` 命令前缀
* `C-b %`：分屏成两个面板
* `C-b <arrow key>`：切换面板
* `C-d`：推出tmux
* `C-b c`：新建窗口
* `C-b pC-b nC-b <number>`：切换窗口
* `C-b d`：后台运行
* `tmux attach -t 0`：重新启动 tmux连接到会话0
* `tmux new -s database`：新建自定义名字窗口
* `tmux rename-session -t 0 database`：重命名当前终端
* `C-b z`：让一个窗格全屏显示。再按一次，把它缩回原来的大小
* `C-b C-<arrow key>`： 向<箭头键>方向调整面板大小
* `C-b ,`：重新命名当前窗口

再看博客 `https://www.hamvocke.com/blog/a-guide-to-customizing-your-tmux-conf/` 稍微配置了一下，不过没有深入体验：
![alt text](/img/ab319bf38e2e4da69ba716664ddc4a4f.png)

## Aliases 与 Dotfiles

<div class="q-box-badge" data-title="Q1">

创建一个 alias dc，让你把 cd 打错时也能正常工作。

</div>

在配置文件 `~/.bashrc` 中加上 `alias dc="cd"` 即可。
![alt text](/img/7726096ee5a6611619645d071821dc0a.png)

<div class="q-box-badge" data-title="Q2">

运行 history | awk '{$1="";print substr($0,2)}' | sort | uniq -c | sort -n | tail -n 10，找出你最常用的 10 条命令，并考虑给它们写更短的 alias。注意：这条命令适用于 Bash；如果你用的是 ZSH，把 history 换成 history 1。

</div> 

运行题目给的命令成功找到常用命令，但是我懒得改了：
![alt text](/img/8203d8e432778637751203438781654f.png)

<div class="q-box-badge" data-title="Q3">

为你的 dotfiles 建一个目录，并把它纳入版本控制。

</div>

用以下命令即可：
```bash
# 回到家目录
cd ~

# 创建 dotfiles 专属文件夹
mkdir ~/dotfiles

# 进入该文件夹
cd ~/dotfiles

# 初始化 Git 仓库
git init
```

![alt text](/img/37522046924bb3454ea4945eb0cdf625.png)

<div class="q-box-badge" data-title="Q4">

至少为一个程序加入配置，比如你的 shell，并做一些定制（刚开始时，哪怕只是通过设置 $PS1 来调整 shell prompt 也可以）。

</div>

在配置文件中加入命令 `PS1="\[\e[1;36m\]\u\[\e[0m\]@\[\e[1;35m\]\h\[\e[0m\]:\[\e[1;33m\]\W\[\e[0m\] \$ "` 来配置shell prompt：
![alt text](/img/fc5d28f1ce3a526c9d496a1c86fbc333.png)

<div class="q-box-badge" data-title="Q5">

配置一种方法，让你能在新机器上快速、自动地安装 dotfiles。这可以简单到只是写一个 shell 脚本，对每个文件执行 ln -s；也可以使用一个专门的工具。

</div>

选择写一个shell脚本：
```bash
#!/bin/bash

# 获取当前脚本所在目录的绝对路径
DOTFILES_DIR=$(cd "$(dirname "$0")"; pwd)

echo "======================================="
echo "  开始自动化部署 Link Cyber Dotfiles  "
echo "======================================="

# 定义一个链接函数：参数1是源文件（仓库里），参数2是目标文件（系统家目录下）
link_file() {
    local source_file="$1"
    local target_file="$2"

    # 如果系统里已经存在该文件/文件夹，且不是软链接，先备份
    if [ -e "$target_file" ] && [ ! -L "$target_file" ]; then
        echo "发现现存的 $target_file ，正在备份至 ${target_file}.bak"
        mv "$target_file" "${target_file}.bak"
    # 如果已经是软链接，先删掉旧的链接
    elif [ -L "$target_file" ]; then
        rm "$target_file"
    fi

    # 创建软链接
    ln -s "$source_file" "$target_file"
    echo "✓ 已成功建立软链接: $target_file -> $source_file"
}

# 执行链接：把仓库里的 zshrc 软链接到 ~/.zshrc
link_file "$DOTFILES_DIR/bashrc" "$HOME/.bashrc"

echo "======================================="
echo "部署完成！请运行 'source ~/.bashrc' 生效。"
echo "======================================="
```
添加权限并且运行完成后成功配置。
脚本流程：
* 找到自己所在的 dotfiles 目录
* 准备创建软链接
* 检查家目录有没有旧的 .zshrc
    * 有 → 备份成 .bak
    * 已有软链接 → 删除
* 创建新软链接
* 告诉你部署完成

<div class="q-box-badge" data-title="Q6">

在一台全新的虚拟机上测试你的安装脚本。

</div>

这个就先暂时不试了，懒得开虚拟机qwq。

<div class="q-box-badge" data-title="Q7">

把你当前所有工具的配置都迁移到 dotfiles 仓库里。

</div>

用命令 `ls -d ~/.??*` 来查找配置文件，发现其实也没什么配置文件需要移动，就一个 `.tmux.conf` , 用命令 ` mv ~/.tmux.conf ~/dotfiles/tmux.conf` 将文件迁移，并且在 `deploy.sh` 文件里面加上 `link_file "$DOTFILES_DIR/tmux.conf" "$HOME/.tmux.conf"` 软连接即可。

再为最后push到github上做准备，dotfiles 目录里新建一个 gitconfig ，填上默认的全局配置信息：
```conf
[user]
    name = 你的GitHub用户名
    email = 你的GitHub绑定邮箱@example.com

[core]
    # 设置 Git 默认的文本编辑器为 nano（或者 vim）
    editor = nano
    # 自动处理 Windows 和 Linux 的换行符转换（对 WSL 用户非常重要）
    autocrlf = input

[color]
    # 让 git status, git diff 等命令的输出带有漂亮的颜色
    ui = auto

[init]
    # 设置新建仓库时的默认分支名为 main（顺应 GitHub 的潮流）
    defaultBranch = main
```
在 `deploy.sh` 文件里面加上 `link_file "$DOTFILES_DIR/gitconfig" "$HOME/.gitconfig` 即可

调试过程：
![alt text](/img/240299c75e6506ed3291f1b7a63dd920.png)
![alt text](/img/e3baa246b13f472eff178c4af97e7317.png)
![alt text](/img/9ccf19ded6d5bfad5ef0d09c59234480.png)

<div class="q-box-badge" data-title="Q7">

把你的 dotfiles 发布到 GitHub。

</div>

在github里面新建dotfiles仓库,运行一下命令发布：
```bash
   cd ~/dotfiles
   # 确保分支名为 main
   git branch -M main
   # 关联远程仓库
   git remote add origin https://github.com/rhys-tt/dotfiles.git
   # 推送代码
   git push -u origin main
```
但是用这个命令会遇到问题，因为早在 2021 年 8 月，GitHub 就彻底禁用了通过终端输入密码来推送代码的机制。只要通过 https:// 的网址来推送，GitHub 就不认登录密码，强制要求输入PAT（Personal Access Token，个人访问令牌） 的长串字符来代替密码。

所以需要去github里面生成一个PAT的令牌才能推送：
![alt text](/img/9b42ea46c2e145a73e06d130cff88223.png)

成功推送！更一劳永逸的应该是ssh，这在接下来的练习中也有实践。

## 远程机器（SSH）

<div class="q-box-badge" data-title="Q1">

进入 ~/.ssh/，检查你是否已经有一对 SSH 密钥。如果没有，就用 ssh-keygen -a 100 -t ed25519 生成一对。建议给密钥设置密码，并配合 ssh-agent 使用，更多信息见这里。

</div>

先用命令 `cd ~/.ssh` 看虚拟机中是否配置过密钥，发现没有这个文件，用命令 `ssh-keygen -a 100 -t ed25519` 生成密钥，`ls -la ~/.ssh` 确认密钥已存在。

在管理员powershell里面用下面命令：
```bash
# 启用 SSH Agent 服务
Set-Service ssh-agent -StartupType Automatic
# 启动服务
Start-Service ssh-agent
Get-Service ssh-agent
ssh-add C:\Users\super\.ssh\id_ed25519
```
启动密钥缓存服务,实现免密登录。

![alt text](/img/33ef299212f2da171c174f6261e92447.png)

<div class="q-box-badge" data-title="Q2">

编辑 .ssh/config，加入下面这样的配置项：

```conf
 Host vm
     User username_goes_here
     HostName ip_goes_here
     IdentityFile ~/.ssh/id_ed25519
     LocalForward 9999 localhost:8888
```

</div>

确认虚拟机ip地址之后进行配置，之后用 `ssh vm` 进行测试：
![alt text](/img/57a9105e39cdd3362bf7f2ca1a6a95c0.png)

<div class="q-box-badge" data-title="Q3">

使用 ssh-copy-id vm 把你的 SSH 公钥复制到服务器上。

</div>

用命令 `ssh-copy-id vm` 配置即可，我第二题顺便做完了。

<div class="q-box-badge" data-title="Q4">

在虚拟机里执行 python -m http.server 8888 启动一个 Web 服务器。然后在你自己的机器上访问 http://localhost:9999，确认自己能访问虚拟机里的这个服务。

</div>

按照命令，可以成功访问：
![alt text](/img/f71accf6cdd3697004cb7c5a4a61f882.png)

<div class="q-box-badge" data-title="Q5">

运行 sudo vim /etc/ssh/sshd_config 编辑 SSH 服务端配置，把 PasswordAuthentication 改成禁用密码认证，再把 PermitRootLogin 改成禁用 root 登录。然后执行 sudo service sshd restart 重启 ssh 服务，再试着重新 SSH 登录。

</div>

用 `ssh vm` 依旧能登录，但是用密码登录和 `root` 用户直接登录就不行了：
![alt text](/img/360c1efd6ca1aa4cb333ed603f51c70d.png)

这个第二讲又搞了三四天，效率还是太低了，怎么学东西学的这么慢......

