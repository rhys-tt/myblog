---
title: missing semester——shell practise
date: 2026-05-14 1:10:35
tags: 
  - shell 
  - missing semester
categories:
  - 学习笔记
description: shell？shell！CS基础在向你招手
---
## 新开始

最近打算用点时间把 The missing semester of your CS education 学一下，补一补最基础的计算机知识，于是打算把练习部分写成博客记录一下。

<div class="q-box-badge" data-title="Q1">

本课程要求你使用类 Unix 的 `Shell`，如 `Bash` 或 `ZSH` 。若你在 Linux 或 macOS 上，无需额外设置。若你在 Windows 上，请确认你用的不是 cmd.exe 或 PowerShell；你可以使用 Windows Subsystem for Linux 或 Linux 虚拟机来获得 Unix 风格的命令行工具。要确认当前 `Shell` 是否合适，可运行 `echo $SHELL`；若输出类似 `/bin/bash` 或 `/usr/bin/zsh` ，就说明没问题。

</div>

这里顺便说一下我的wsl艰难安装史。大概是在W4terCTF开赛前想起之前没安装wsl，每次开虚拟机切到linux系统还是太麻烦了，还占内存，于是开始动手安装，本以为一句 `wsl --install` ,再重启电脑就可以了，结果这只是痛苦的开始......，重启之后依旧显示linux下没有可用分发，我开始问ai我这是什么问题，于是查虚拟化开了没，需要的配置通通检查了一遍，没啥问题，再次重启--再次失败，还是没装上。又继续折腾，还把windows系统从家庭版升级到了专业版，然而呢，还是不行。当时还问了一下其他人，怎么别人一下子就装好了，我搞这么久还是不行?折腾一晚上无果就先放弃去打比赛了，最近闲下来又开始研究，但是这次学聪明了，直接给codex 带着`gpt5.5 xhigh`，刚开始codex还是跟我之前操作查了一通发现不行，跑了四五轮之后终于发现了问题.......

```text
这次 WSL 一直失败的真正原因大概是这样：

WSL 程序本体其实已经在，但 Windows 的两个核心功能没成功启用：
Microsoft-Windows-Subsystem-Linux 和 VirtualMachinePlatform

每次重启时 Windows 都在提交这些功能，但失败后回滚，所以你看到：
“我们无法完成这些更新，正在撤销更改”

日志里的关键错误是：
0x800f0922，底层是 NetSetupAI.dll 安装网络组件失败，报 ERROR_MOD_NOT_FOUND

具体卡在安装 Hyper-V/WSL2 网络组件 ms_l1vhlwf，它是 WSL2 虚拟网络要用的组件。

根因不是系统保护太强，也不是你的个人文件问题，而是 VMware 网络组件残留坏了：
vmware_bridge 还在网络配置里，但它要调用的 vmnetbridge.dll 指向 C:\Program Files (x86)\VMware\...，那个位置文件不存在。Windows 安装 WSL2 网络组件时会通知所有网络组件，结果调用这个坏掉的 VMware 通知对象时失败，整个更新就回滚。
```

我想起来了，年初的时候感觉C盘快满了，我啥也不懂把C盘的Program Files想把文件移到D盘，当时没成功，我以为没啥影响。事实证明不要随便移动C盘的文件，血的教训。
总而言之，终于用上wsl了：
![alt text](/img/6464baef95b70a09558c7d97367002a1.png)

<div class="q-box-badge" data-title="Q2">

`ls` 的 `-l` 选项（flag）作用是什么？运行 `ls -l /` 并观察输出。每一行最前面的 10 个字符分别代表什么？（提示：`man ls`）

</div>

ls -l 会以 **长格式（long listing）** 列出目录内容，不仅显示文件名，还会输出文件的详细元数据，包括权限、所有者、大小、修改时间等信息。
![](/img/2d6f3be62f9bae162290f692cbce59c5.png)

运行 ls -l / 后，每一行开头的 10 个字符格式为：-rwxr-xr-x（示例），拆成 4 部分理解：


| 位置       | 含义             | 说明                                                               |
| :--------- | :--------------- | :----------------------------------------------------------------- |
| 第 1 位    | **文件类型**     | `-`普通文件 /`d`目录 /`l`符号链接 /`b`块设备 /`c`字符设备 /`p`管道 |
| 第 2-4 位  | **所有者权限**   | `r`读 /`w`写 /`x`执行（`-`表示无权限）                             |
| 第 5-7 位  | **所属组权限**   | 同上，是文件所属用户组的权限                                       |
| 第 8-10 位 | **其他用户权限** | 同上，是系统中其他所有用户的权限                                   |

<div class="q-box-badge" data-title="Q3">

在命令 `find ~/Downloads -type f -name "*.zip" -mtime +30` 中，`*.zip` 是一个 「glob」。什么是 `glob` ？新建一个测试目录并创建一些文件，试试 `ls *.txt 、ls file?.txt 、ls {a,b,c}.txt` 等模式。参见 Bash 手册中的 Pattern Matching 。

</div>

glob 是 Shell 提供的模式匹配（通配符）功能，用来匹配文件名。

先创建测试目录和文件：

```cmd
mkdir testglob && cd testglob
touch a.txt b.txt c.txt file1.txt file2.txt fileab.txt test.zip
```

然后依次测试命令：
![](/img/de09b52c1f60d36941c4d685d636dea0.png)

可以看到各个命令的作用为：


| 命令             | 模式说明                               | 匹配的文件                                                   |
| :--------------- | :------------------------------------- | :----------------------------------------------------------- |
| `ls *.txt`       | `*`匹配任意字符                        | `a.txt` `b.txt` `c.txt` `file1.txt` `file2.txt` `fileab.txt` |
| `ls file?.txt`   | `?`匹配**单个**任意字符                | `file1.txt` `file2.txt`（`fileab.txt`有两个字符，不匹配）    |
| `ls {a,b,c}.txt` | `{}`大括号展开，匹配逗号分隔的任意一个 | `a.txt` `b.txt` `c.txt`                                      |

<div class="q-box-badge" data-title="Q4">

'单引号'、"双引号" 和 &#36;'ANSI引号' 有什么区别？写一条命令，输出一个同时包含字面量 $ 、! 和换行符的字符串。参见 Quoting 。


</div>

写一条符合题目的命令：

```cmd
echo $'The price is $100!\nThank you!'
```

![alt text](/img/1f7b614181ad4f1fd8cdbe87cd19fcf0.png)

* $' ' 解析 \n 为换行符
* $ 和 ! 被当作字面量输出，不会被 Shell 解析

三种引号的区别：


| 引号类型            | 解析规则     | 特殊字符处理                                                                             |
| :------------------ | :----------- | :--------------------------------------------------------------------------------------- |
| **单引号`' '`**     | 完全字面解析 | 所有字符都失去特殊含义，包括`$`、`!`、`\`、换行                                          |
| **双引号`" "`**     | 部分解析     | 会解析`$`（变量 / 命令替换）、`\`（转义）、```，但`!`在非交互式 Shell 中会被当作普通字符 |
| **ANSI 引号`$' '`** | 支持转义序列 | 支持`\n`（换行）、`\t`（制表符）、`\xHH`（十六进制）等 ANSI 转义，同时保留单引号的字面性 |

<div class="q-box-badge" data-title="Q5">

`Shell` 有三条标准流：stdin（0）、stdout（1）、stderr（2）。运行 `ls /nonexistent /tmp` ，把 `stdout` 和 `stderr` 分别重定向到两个文件。你将如何把两者都重定向到同一个文件？参见 Redirections。

</div>

三个标准流的含义：

* stdin：标准输入，文件描述符 0
* stdout：标准输出，文件描述符 1
* stderr：标准错误，文件描述符 2

分别定向到两个文件：

```cmd
ls /nonexistent /tmp > stdout.txt 2> stderr.txt
```

* `> stdout.txt`：将 stdout（描述符 1）重定向到 stdout.txt
* `2> stderr.txt`：将 stderr（描述符 2）重定向到 stderr.txt

同时重定向到同一个文件:

```cmd
ls /nonexistent /tmp > combined.txt 2>&1
```

* `> combined.txt`: 把标准输出（1）重定向到 combined.txt
* `2>`: 重定向标准错误
* `&1`指向 1 的位置（不是文件，是文件描述符）

操作示意图：
![alt text](/img/4c60074f15ac3032b472024338b65f1f.png)

<div class="q-box-badge" data-title="Q6">

`$?` 保存上一条命令的退出状态（0 表示成功）。`&&` 仅在前一条成功时执行后一条；`||` 仅在前一条失败时执行后一条。写一个一行命令：仅当 `/tmp/mydir` 不存在时才创建它。参见 Exit Status 。

</div>

命令：

```cmd
test ! -d /tmp/mydir && mkdir /tmp/mydir
```

验证：
![alt text](/img/e45af8966501c6346c3f0c9ff92d58ab.png)

<div class="q-box-badge" data-title="Q7">

为什么 `cd` 必须是 `Shell` 内建命令，而不能是独立程序？（提示：想想子进程能影响和不能影响父进程的哪些状态。）

</div>

当执行一个外部程序时，`Shell` 会创建一个子进程来运行它。子进程的工作目录是独立的，无法修改父进程（Shell）的工作目录。如果 cd 是外部程序，它修改的只是自己的工作目录，执行完就退出了，对 Shell 本身毫无影响。所以，`cd` 必须作为 `Shell` 内建命令，直接运行在 `Shell` 进程内部，才能修改 `Shell` 的当前工作目录。

<div class="q-box-badge" data-title="Q8">

写一个脚本，接收文件名参数（$1），用 `test -f` 或 `[ -f ... ]` 检查该文件是否存在，并根据结果输出不同提示。参见 Bash Conditional Expressions 。

</div>

脚本：

```bash
#!/bin/bash

# 接收第一个参数作为文件名
file="$1"

# 检查参数是否为空
if [ -z "$file" ]; then
    echo "用法: $0 <文件名>"
    exit 1
fi

# 检查文件是否存在且为普通文件
if [ -f "$file" ]; then
    echo "文件 '$file' 存在且是普通文件"
else
    echo "文件 '$file' 不存在或不是普通文件"
fi
```

* `-z`: zero，长度为 0 → 没传参数
* `$0`: 脚本自己的名字
* `exit 1`：退出脚本，返回错误码（非 0 表示错误）
* `fi`: if 的结束标记（固定语法）

测试：
![alt text](/img/4e92ffc940ab5ca8506ec84d8308b5b3.png)

* `chmod`：change mode（修改文件权限）
* `+x`: 加上执行权限（x = execute）
* `check.sh`: 要修改权限的文件

<div class="q-box-badge" data-title="Q9">

把上一题完成的脚本保存为文件（如 check.sh）。先运行 `./check.sh somefile` ，会发生什么？然后执行 `chmod +x check.sh` 再试一次。为什么这一步是必须的？（提示：比较 `chmod` 前后的 `ls -l check.sh` 输出）

</div>

欸？刚才上一题好像就是保存成脚本再运行的......
如果没有`chmod +x check.sh`, 直接运行 `./check.sh somefile` ,会报错：`Permission denied`（权限被拒绝），因为脚本文件默认没有可执行权限。

![alt text](/img/297d3d3704230c0a9f668f7a16bc9dc3.png)
可以看到运行完之后有了x权限。

<div class="q-box-badge" data-title="Q10">

在脚本的 set 选项（flag）里加入 -x 会发生什么？写个简单脚本试试并观察输出。参见 The Set Builtin 。

</div>

`set -x`会让 Shell 在执行每一条命令前，先把命令展开并打印出来（以 + 开头）。可以看到变量替换、命令替换后的真实执行内容，方便调试脚本。

测试脚本：

```bash
#!/bin/bash
set -x  # 开启调试模式
name="testfile"
touch "$name.txt"
ls -l "$name.txt"
```

测试：
![alt text](/img/89334147fb9a565249e62a488a365164.png)
每一步的命令都会被打印出来，方便排查问题。

<div class="q-box-badge" data-title="Q11">

写一条命令，把文件复制为带当天日期的备份文件名（例如 notes.txt → notes_2026-01-12.txt）。（提示：`$(date +%Y-%m-%d)）`参见 `Command Substitution` 。

</div>

依次执行一下命令：

```bash
# 先创建测试文件
echo "test" > notes.txt

# 执行备份命令
cp notes.txt "notes_$(date +%Y-%m-%d).txt"

# 查看结果
ls notes*.txt
```

* `ls notes*txt`: 列出当前目录下所有名字以 `notes` 开头、以 `txt` 结尾的文件
* `$(date +%Y-%m-%d)`:
  * `%Y` → 4 位年份 → 2026
  * `%m` → 2 位月份 → 05
  * `%d` → 2 位日期 → 12
  * `$()`: 命令替换

测试结果：
![alt text](/img/991e522c59c19bad3f6d90436d1d59c9.png)

<div class="q-box-badge" data-title="Q12">

修改讲义中的「复现偶尔才会失败的测试」脚本（flaky test），使它能够从命令行参数接收测试命令，而不是在脚本中写死 cargo test my_test。（提示：`$1` 或 `$@`）参见 `Special Parameters` 。

</div>

修改后的脚本：

```bash
#!/bin/bash
set -euo pipefail

# 检查用户是否传入了测试命令
if [ $# -eq 0 ]; then
    echo "用法: $0 <测试命令>"
    echo "示例: $0 'cargo test my_test'"
    exit 1
fi

# 把所有命令行参数存到变量里（核心修改点）
TEST_COMMAND="$@"

# 后台运行CPU压力测试
stress --cpu 8 &
STRESS_PID=$!

# 设置日志文件
LOGFILE="test_runs_$(date +%s).log"
echo "Logging to $LOGFILE"

# 循环运行测试，直到失败
RUN=1
while $TEST_COMMAND > "$LOGFILE" 2>&1; do
    echo "Run $RUN passed"
    ((RUN++))
done

# 清理CPU压力进程
kill $STRESS_PID

# 报告失败信息
echo "Test failed on run $RUN"
echo "Last 20 lines of output:"
tail -n 20 "$LOGFILE"
echo "Full log: $LOGFILE"
```

* `$#`: 脚本接收到的参数个数,如果参数个数为 0，直接提示用法并退出，避免脚本空跑
* `$@`: 是 Shell 特殊参数，代表所有命令行参数，相比 $1，$@ 能处理带空格、带选项的复杂命令，更通用

测试结果：
![alt text](/img/bb33df1df74be01345fd1d5fe0a72197.png)
自然是没有成功运行，但是脚本本身逻辑没问题。

<div class="q-box-badge" data-title="Q13">

使用管道找出你「home 目录」中最常见的 5 种文件扩展名。（提示：组合 find 、grep / sed / awk、sort、uniq -c 以及 head）

</div>

用命令：

```bash
find ~ -type f | sed -nE 's/.*\.([^.]+)$/\1/p' | sort | uniq -c | sort -nr | head -5
```

* `find`：查找文件工具
* `~`：主目录（/home/super）
* `-type f`：只找普通文件（不找目录、链接）
* `sed`：字符串处理工具
* `-n`：只输出匹配成功的行
* `-E`：使用扩展正则表达式
* `s/原内容/新内容/`：替换语法
* `.*`: 匹配任意字符（文件名前面部分）
* `\.`： 匹配一个点 .
* `([^.]+)`: 匹配扩展名
* `[^.]`: 不是点的字符
* `+`: 至少一个
* `()`: 把扩展名保存起来
* `$`： 行尾（确保是文件最后后缀）
* `\1`: 取出前面括号里保存的扩展名
* `uniq`：去掉重复行
* `-c：count`: 统计出现次数
* `sort`：排序
* `-n`：按数字排序
* `-r`：倒序（从大到小）
* `head -5`: 只取前 5 行

运行后显示：
![alt text](/img/ca0ee734603faf6bc0974e8f7d2b52b0.png)
欸，为什么这些拓展名这么奇怪呢？
因为这些文件根本没有后缀，这些是 Linux 系统文件，它们没有 .txt .sh 这种后缀。~ 目录里大部分都是：系统隐藏文件、无后缀的配置文件、日志文件。
如果搜当前目录的话，结果会正常一点：
![alt text](/img/5753de8d4961dc0968ec806d2ce75921.png)

<div class="q-box-badge" data-title="Q14">

xargs 会把 stdin 的每一行转换为命令参数。结合 find 和 xargs（不要用 find -exec），找出目录中所有 .sh 文件，并用 wc -l 统计每个文件行数。加分项：正确处理文件名中的空格。（提示：-print0 和 -0）参见 man xargs 。

</div>

执行命令：

```bash
find . -type f -name "*.sh" -print0 | xargs -0 wc -l
```

* -print0: 输出文件名时，用空字符（\0） 分隔，而不是默认的换行符
* -0: 告诉 xargs，输入的分隔符是空字符，而不是默认的空格 / 换行 / 制表符
* xargs：负责把数据流变成命令参数，传给 wc
* wc -l: word count，对每个传入的文件执行wc -l命令，统计文件的行数

测试：
![alt text](/img/338eeea3b61167f2afbd9652c883ce51.png)

<div class="q-box-badge" data-title="Q15">

使用 curl 获取 课程网站 的 HTML，并通过 grep 统计列出了多少讲。（提示：找出每讲课程名称在那份 HTML 中的共性；用 curl -s 关闭进度输出。）

</div>

主要到课程网站都是 `https://missing.csail.mit.edu/2026/xxxxx` 的格式，
用命令：

```bash
curl -s https://missing.csail.mit.edu/2026/ | grep -c 'href="/2026/'
```

* curl -s: 静默模式（silent）获取网页内容，不显示进度条和错误信息
* grep -c: -c 表示统计匹配的行数，也就是匹配成功的次数
* 'href="/2026/': 匹配所有指向 /2026/ 下课程页面的链接，这是每节课url链接的共性特征

测试：
![alt text](/img/a10030fc9444639ce1369f144311b382.png)
可以看到一共有九节课，希望五月可以学完（好多事啊qwq）

<div class="q-box-badge" data-title="Q16">

jq 是处理 JSON 的强大工具。用 curl 获取示例数据 https://microsoftedge.github.io/Demos/json-dummy-data/64KB.json，再用 jq 提取 version 大于 6 的人员姓名。（提示：先 jq . 看结构；再试 jq '.[] | select(...) | .name'）

</div>

按照题目提示依次运行一下命令：

```bash
# 1. 先看整体结构
curl -s https://microsoftedge.github.io/Demos/json-dummy-data/64KB.json | jq .

# 2. 只取 name 字段
curl -s https://microsoftedge.github.io/Demos/json-dummy-data/64KB.json | jq '.[] | select(.version > 6) | .name'
```

首先可以看到结构:
![alt text](/img/31788b4745e0bb72a9b7920b746ee40f.png)
有 `name`、`language`、`id`、`bio`、`version` 五个字段。
接下来就查找 version 大于 6 的人员姓名：
![alt text](/img/a7dc49ec77d565a2b90e669c570c76b8.png)

* `jq '.[]'`: 把 JSON 数组展开成一个个单独的对象
* `select(.version > 6)`: 只保留 version 字段大于 6 的对象
* `| .name`: 从过滤后的对象中，只取出 name 字段的值

<div class="q-box-badge" data-title="Q17">

awk 可以按列值过滤行并改写输出。例如，awk '$3 ~ /pattern/ {$4=""; print}' 会只输出第三列匹配 pattern 的行，并省略第四列。请写一个 awk 命令：只输出第二列大于 100 的行，并交换第一列和第三列。可用这条命令测试：printf 'a 50 x\nb 150 y\nc 200 z\n'

</div>

用命令：

```bash
awk '$2 > 100 { print $3, $2, $1 }'
```

测试题目给的样例：

```bash
printf 'a 50 x\nb 150 y\nc 200 z\n' | awk '$2 > 100 { print $3, $2, $1 }'
```

输出结果：
![alt text](/img/74da5f85bfc99aea9d519623b5599296.png)

* 第一行 `a 50 x` 因为 `50 < 100` 被过滤掉了
* 第二、三行满足条件，输出时交换了第一列和第三列

<div class="q-box-badge" data-title="Q18">

拆解讲义中的 SSH 日志处理管道：每一步分别做了什么？然后仿照它构建一个管道，从 ~/.bash_history（或 ~/.zsh_history）中找出你最常使用的 Shell 命令。

</div>

解析这条命令：

```bash
missing:~$ ssh myserver 'journalctl -u sshd -b-1 | grep "Disconnected from"' \
  | sed -E 's/.*Disconnected from .* user (.*) [^ ]+ port.*/\1/' \
  | sort | uniq -c \
  | sort -nk1,1 | tail -n10 \
  | awk '{print $2}' | paste -sd,
postgres,mysql,oracle,dell,ubuntu,inspur,test,admin,user,root
```

* `ssh myserver`: 连到服务器 `myserver`
* `journalctl -u sshd -b-1`: 查看上一次开机（-b-1）以来的`sshd`日志
* `grep "Disconnected from"`：只抓包含 "Disconnected from"（断开连接）的日志
* `sed -E 's/.*Disconnected from .* user (.*) [^ ]+ port.*/\1/'`: 将用户名提取出来，靠`(.*)`匹配
* `sort | uniq -c`: 统计每个用户断开了多少次
* `sort -nk1,1 | tail -n10`: 按次数从小到大排序，取断开最多的前十
* `awk '{print $2}'`: 只要输出用户名，不要次数
* `paste -sd,`: 把每行用逗号连起来
  总体思路：连上服务器 → 抓 SSH 断开日志 → 提取用户名 → 统计次数 → 取断开最多的 10 个用户 → 用逗号拼成一行输出

用命令：

```bash
history | awk '{print $2}' | sort | uniq -c | sort -nr | head -10
```

查找最常用的shell命令

* `awk '{print $2}'`: 提取命令名
* `head -10`: 取前 10 个，即最常用的 10 个命令

测试结果：
![alt text](/img/5d07e76fab71fd8434448645ba3791c0.png)
果然最常用的是ls（其实是刚开始用）

这个第一讲作业也是分了两个晚上才搞完，磨磨蹭蹭的，前一天搞到快一点还要上早八就放到今晚了，希望接下来也能继续坚持......其实深度学习已经一个月没碰了，真的能学下去吗，边学边看吧。
