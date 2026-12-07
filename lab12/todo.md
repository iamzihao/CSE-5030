# Lab 12 Todo List

## 0. 先搞懂 `coffer.tar`、镜像、容器、源码、QEMU 到底是什么

### 先分清 5 个东西

- `coffer.tar`：Docker 镜像归档文件，通常是别人用 `docker save` 导出来的
- Docker `image`：实验环境模板，里面装好了依赖
- Docker `container`：你实际启动出来跑命令的环境
- `coffer/` 源码目录：你真正要阅读、修改、编译的代码
- `QEMU`：在容器里启动的 RISC-V 模拟器，Coffer 跑在这里面

### 一句话理解

这次 lab 不是“把源码做进镜像里再做作业”，而是：

- 用 `coffer.tar` 导入一个现成 Docker 环境
- 单独 `git clone` 一份 `coffer` 源码
- 创建容器时把宿主机上的 `coffer/` 挂载到容器里的 `/root/coffer`
- 在容器里执行 `setup.sh`、`make`、`mkroot.sh`、`run-qemu.sh`
- 最终在 QEMU 里跑起来 Coffer，再做分析题、写 `enclave application`、做 `agent skill`

### 正确关系图

```text
TA 给你 coffer.tar
        ->
docker load
        ->
本机有了 Docker image
        ->
git clone coffer 源码
        ->
docker create/start/exec
        ->
把宿主机 coffer/ 挂载到容器里的 /root/coffer
        ->
在容器里编译并启动 QEMU
        ->
在 QEMU 里运行 Coffer 和 enclave app
```

### 哪些步骤在宿主机做，哪些步骤在容器里做

宿主机做：

- 下载或拿到 `coffer.tar`
- `docker load -i coffer.tar`
- `git clone https://github.com/Compass-All/coffer.git`
- `git checkout v2`
- `git submodule update --init --recursive`
- `docker create`
- `docker start`
- `docker exec`

容器里做：

- `cd /root/coffer`
- `./setup.sh`
- `make clean_all && make`
- `./scripts/mkroot.sh`
- `./scripts/run-qemu.sh | tee coffer.log`

### 最容易混淆的点

- `coffer.tar` 不是源码仓库，只是实验环境
- `docker load` 不会帮你自动拿到 `coffer/` 源码
- 你改的是宿主机上的 `coffer/` 目录，不是“去改镜像”
- 容器只是借用挂载进去的 `coffer/` 目录来编译和运行
- 如果 TA 已经给了 `coffer.tar`，优先 `docker load`，不需要先 `docker build`

## 1. 总流程先看一眼

```text
检查工具 / 路径 / Docker
    ->
获取并准备 Coffer
    ->
在 Docker 内 setup + make
    ->
制作 rootfs 并启动 QEMU
    ->
截图证明 Coffer 跑通
    ->
选至少 2 个分析题
    ->
用 LLM 提问并保存 prompt
    ->
在真实源码中核对文件和行号
    ->
写自己的 enclave application
    ->
让 QEMU 跑出学号和姓名
    ->
设计一个 agent skill
    ->
整理 report.md
```

## 2. 这次最终要交什么

按题面，最终至少要有这些内容：

1. `Run Coffer`
   - QEMU 成功运行且 enclave 成功启动的截图
2. `LLM-Assisted Analysis`
   - 至少 2 道题
   - 每题都要有：
     - 你给 LLM 的原始 prompt
     - LLM 回答总结
     - 你自己核对出的源码文件、行号、简短说明
3. `Step 3 Enclave Application`
   - 你的 enclave 源码截图
   - QEMU 中打印学号和姓名的截图
4. `Agent Skill`
   - 你创建的 skill 截图

## 3. Step 1：确认路径和基础工具

### 要做什么

确认 PDF、课程目录、`git`、`docker`、`make` 是否存在。

### 为什么这么做

这次 lab 很依赖 Docker 和构建工具。先预检，能避免做到一半才发现根本跑不起来。

### 指令

```bash
cd /home/lzh/CSE5030
ls -l /home/lzh/CSE5030/lab12/lab12.pdf
command -v git
command -v docker
command -v make
command -v gcc
command -v riscv64-unknown-linux-gnu-gcc
command -v riscv64-unknown-elf-gcc
```

### 指令含义

- `cd /home/lzh/CSE5030`：进入课程工作目录
- `ls -l ...lab12.pdf`：确认题目 PDF 存在
- `command -v xxx`：检查某个命令当前能不能直接调用

## 4. Step 2：确认 Docker 权限

### 要做什么

确认当前用户是否能直接用 Docker。

### 为什么这么做

题面推荐用 Docker。不能用 Docker，后面的标准流程就会卡住。

### 指令

```bash
docker ps
groups
```

### 指令含义

- `docker ps`：测试 Docker daemon 是否可访问
- `groups`：看自己是否在 `docker` 组

### 可能的现象

如果 `docker ps` 报权限错误，通常表示：

- 当前用户不在 `docker` 组
- 或 Docker 服务没启动

## 5. Step 3：获取 Coffer 源码

### 要做什么

克隆 `Coffer`，切到题面指定的 `v2`。

### 为什么这么做

报告和源码验证最好和题面同版本一致，否则文件名和代码位置可能不一样。

### 指令

```bash
cd /home/lzh/CSE5030
git clone https://github.com/Compass-All/coffer.git
cd coffer
git checkout v2
git submodule update --init --recursive
```

### 指令含义

- `git clone ...`：下载 Coffer 仓库
- `git checkout v2`：切到题面要求版本
- `git submodule update --init --recursive`：拉取子模块

## 6. Step 4：如果 submodule 拉取失败，先修 SSH 问题

### 要做什么

如果 `git submodule update --init --recursive` 失败，检查是不是子模块 URL 用了 SSH。

### 为什么这么做

我实际核对临时仓库时，遇到过下面这个报错：

```text
git@github.com: Permission denied (publickey).
fatal: Could not read from remote repository.
```

报错原因是：

- 子模块 URL 是 `git@github.com:...`
- 当前环境没有对应 GitHub SSH 私钥

### 修复指令

```bash
cd /home/lzh/CSE5030/coffer
git submodule set-url coffer-opensbi https://github.com/Compass-All/coffer-opensbi.git
git submodule set-url coffer-emodules https://github.com/Compass-All/coffer-emodules.git
git submodule update --init --recursive
```

### 指令含义

- `git submodule set-url ...`：把子模块地址从 SSH 改成 HTTPS
- 再次执行 `git submodule update`：重新拉取子模块

### 报错复盘

- 为什么会报错：因为 `git@github.com` 走的是 SSH，而不是公开 HTTPS 下载
- 如何判断：报错里有 `Permission denied (publickey)`
- 如何解决：改 HTTPS 或配置好自己的 GitHub SSH key

## 7. Step 5：导入 TA 提供的 Docker 镜像（推荐）

### 要做什么

优先把 TA 提供的 `coffer.tar` 导入本机 Docker。

### 为什么这么做

题面明确写了：

- `Manual build is not recommended`
- 拿到 image 之后，仍然需要单独 `clone Coffer`

也就是说，推荐路线是“镜像提供环境，源码单独克隆并挂载到容器里”，而不是自己从源码构建镜像。

### 指令

```bash
docker load -i /home/lzh/CSE5030/lab12/coffer.tar
docker image ls
```

### 指令含义

- `docker load -i ...`：把 `coffer.tar` 导入 Docker 本地镜像库
- `docker image ls`：确认导入后的镜像名和标签

### 备选方案

如果 TA 没给现成镜像，才考虑手工构建：

```bash
cd /home/lzh/CSE5030/coffer
docker build -t coffer:lab12 .
```

手工构建只是备选，不是题面推荐路线。

## 8. Step 6：创建并进入容器

### 要做什么

创建实验容器，然后进入容器内部。

### 为什么这么做

后面的 `setup.sh`、`make`、`mkroot.sh`、`run-qemu.sh` 都要在容器里跑。

### 指令

如果 `docker load` 后的镜像名比较乱，先手工打一个稳定标签：

```bash
docker image ls
docker tag <导入后的镜像名或镜像ID> coffer:lab12
```

然后再创建容器：

```bash
cd /home/lzh/CSE5030
docker create --name coffer_test -it -w /root -v $(pwd)/coffer:/root/coffer --privileged coffer:lab12 /bin/bash
docker start coffer_test
docker exec -it coffer_test /bin/bash
```

### 指令含义

- `docker create`：创建容器但先不进入
- `--name coffer_test`：给容器命名
- `-w /root`：进入容器后默认工作目录是 `/root`
- `-v $(pwd)/coffer:/root/coffer`：把主机上的 `coffer` 挂载到容器里
- `--privileged`：给容器更高权限，方便模拟器和系统构建
- `coffer:lab12`：这里是假设你已经把导入的镜像重新打成了稳定标签；如果你保留原镜像名，就替换成原名字
- `docker start`：启动容器
- `docker exec -it ... /bin/bash`：进入容器交互式 shell

## 9. Step 7：在容器内准备依赖

### 要做什么

运行 `setup.sh`，再整体编译。

### 为什么这么做

我核对过真实仓库，`setup.sh` 会准备：

- `u-boot`
- `busybox`

这些是后面构建 rootfs 和启动系统的基础。

### 指令

```bash
cd /root/coffer
./setup.sh
make clean_all && make
```

### 指令含义

- `./setup.sh`：下载并准备 `u-boot`、`busybox`
- `make clean_all`：清理旧构建
- `make`：重新完整编译 Coffer

## 10. Step 8：制作 rootfs 并启动 QEMU

### 要做什么

生成 rootfs，并在 QEMU 中运行。

### 为什么这么做

只有真正跑到 QEMU，后面你才能截图、跑 `eapp`、验证输出。

### 指令

```bash
cd /root/coffer
./scripts/mkroot.sh
./scripts/run-qemu.sh | tee coffer.log
```

### 指令含义

- `./scripts/mkroot.sh`：制作 root filesystem
- `./scripts/run-qemu.sh`：启动 QEMU
- `| tee coffer.log`：一边看输出，一边把完整日志保存到 `coffer.log`

### 退出 QEMU

```text
Ctrl + A
然后按 X
```

## 11. Step 9：完成第一组截图

### 要做什么

截图保存“QEMU 成功跑起来、enclave 成功执行”的证据。

### 为什么这么做

这是题面第一项提交内容，不是可选项。

### 你至少该截到什么

- QEMU 已正常启动
- `/prog/host/test_eapp /prog/enclave/eapp_write` 或你自己的程序运行成功
- 能看见 enclave 相关输出

## 12. Step 10：建立源码理解总图

### 要做什么

先把三层角色记成一个固定框架。

### 为什么这么做

你后面选题时，如果脑子里没有总图，很容易在源码里迷路。

### 先记住

```text
U-mode: eapp
S-mode: Enclave Runtime
M-mode: Security Monitor
```

## 13. Step 11：选至少 2 道分析题

### 要做什么

从题面 5 道问题里，先挑至少 2 道。

### 为什么这么做

你后面提问、搜源码、写报告都要围绕这几道题，不先选会很散。

### 推荐选择顺序

如果基础比较弱，推荐优先选：

1. `What does S-mode manage? What does M-mode manage?`
2. `What is the enclave creation flow?`

第三优先可选：

3. `How does LPMP handle the case when the number of active enclaves exceeds the available PMP registers?`

## 14. Step 12：给 LLM 提问并保存原始 prompt

### 要做什么

对每道题都写一个明确 prompt，并把原文保存下来。

### 为什么这么做

题面要求提交：

- `The exact prompt you gave the LLM`

所以不能只记大意，必须保存原文。

### prompt 模板

```text
Please help me understand the Coffer v2 codebase.
Question: TODO

Requirements:
1. Explain the flow in plain language.
2. Point me to the likely source files and functions.
3. Distinguish U-mode, S-mode, and M-mode responsibilities.
4. If uncertain, say what needs to be verified in source.
```

### 你该怎么保存

- 直接复制到 `report.md` 对应题目位置
- 或先记到临时笔记，再回填

## 15. Step 13：开始源码人工核对

### 要做什么

根据 LLM 给出的线索，在真实 Coffer 源码里找文件和行号。

### 为什么这么做

题面最关键的要求就是：

- LLM 说了不算
- 你必须自己在真实源码里确认

### 建议先看的真实路径

我已经核对这些路径真实存在：

- `include/enclave/host_ops.h`
- `include/enclave/enclave_ops.h`
- `include/emodules/ecall.h`
- `user_mode/src/host_app/test_eapp.c`
- `user_mode/src/host_app/util/host_util.c`
- `user_mode/src/enclave_app/eapp_write.c`
- `tools/rootfs/script`

### 搜索指令

```bash
cd /home/lzh/CSE5030/coffer
rg -n "create_enclave|enter_enclave|resume|ecall|SBI|PMP|LPMP|fork" include user_mode coffer-opensbi coffer-emodules
```

### 指令含义

- `rg -n`：递归搜索并显示行号
- 后面的关键词：按你分析题里的关键概念去搜
- `include user_mode coffer-opensbi coffer-emodules`：把搜索范围限制在最相关目录

## 16. Step 14：先核对创建和进入 enclave 的入口

### 要做什么

先看 `test_eapp.c` 和 `host_util.c`。

### 为什么这么做

这两处是最容易建立“host 如何启动 enclave”直觉的入口。

### 我已经帮你核对到的事实

`user_mode/src/host_app/test_eapp.c` 的主线是：

```text
读取 payload 路径
    ->
create_enclave()
    ->
enter_enclave(...)
```

### 指令

```bash
cd /home/lzh/CSE5030/coffer
rg -n "create_enclave|enter_enclave|__ecall_ebi_create|__ecall_ebi_enter" user_mode include
```

### 指令含义

- 找 enclave 创建与进入相关调用点
- 帮你把 “host app -> ecall interface” 这段链路先串起来

## 17. Step 15：核对 `ecall` / `SBI` 入口

### 要做什么

找 `ecall` 和主机侧/运行时侧封装。

### 为什么这么做

分析题里很多“跨层进入”都要从这里往下追。

### 指令

```bash
cd /home/lzh/CSE5030/coffer
rg -n "ecall|__ebi_call|__ecall|SBI_EXT" include user_mode coffer-opensbi coffer-emodules
```

### 指令含义

- `ecall`：找底层调用指令
- `__ebi_call` / `__ecall`：找封装函数
- `SBI_EXT`：找 SBI 扩展号和服务接口

## 18. Step 16：核对 `PMP` / `LPMP`

### 要做什么

如果你选了 `PMP` 或 `LPMP` 相关问题，就集中搜索这两个关键词。

### 为什么这么做

这是题面专门点出来的核心概念，必须落到真实实现。

### 指令

```bash
cd /home/lzh/CSE5030/coffer
rg -n "PMP|pmp|LPMP|lpmp|LRU|lru" include coffer-opensbi coffer-emodules
```

### 指令含义

- 搜索大小写两种写法
- 把范围集中在 monitor / emodule / 头文件区域

## 19. Step 17：把每道分析题整理成固定模板

### 要做什么

每道题都按统一格式整理。

### 为什么这么做

这样你写报告时不会漏项。

### 固定模板

```text
Question: TODO

Exact prompt:
TODO

LLM answer summary:
TODO

Verification:
- Source file(s): TODO
- Line number(s): TODO
- Brief explanation: TODO
```

## 20. Step 18：先看参考 eapp

### 要做什么

先阅读 `user_mode/src/enclave_app/eapp_write.c`。

### 为什么这么做

这是题面明确给出的参考文件，而且它最简单，最适合改成你的版本。

### 指令

```bash
cd /home/lzh/CSE5030/coffer
ls -l user_mode/src/enclave_app/eapp_write.c
sed -n '1,120p' user_mode/src/enclave_app/eapp_write.c
```

### 指令含义

- `ls -l`：确认文件存在
- `sed -n '1,120p'`：查看文件内容

### 你会看到什么

它本质上就是：

- 定义一个字符串
- 调用 `write`
- 把字符串输出出来

## 21. Step 19：写你自己的 enclave application

### 要做什么

基于 `eapp_write.c` 写一个你自己的版本，例如：

- `eapp_lab12.c`

### 为什么这么做

题面要求你自己的应用至少打印：

- `Student ID`
- `name`

### 最稳妥做法

```text
复制 eapp_write.c
    ->
改字符串内容
    ->
输出你的学号和姓名
```

### 示例输出目标

```text
Student ID: 12532588
Name: Li Zihao
```

## 22. Step 20：确认新程序会被编进产物

### 要做什么

重新编译 `user_mode` 或整体工程。

### 为什么这么做

我核对过 `user_mode/Makefile`，它会自动收集：

- `src/enclave_app/*.c`

所以你只要把新文件放在这个目录，多数情况下重新 `make` 就会编进 `build/prog/enclave/`。

### 指令

```bash
cd /root/coffer
make clean_all && make
```

### 指令含义

- 重新完整编译，确保新 `eapp` 被包含进输出目录

## 23. Step 21：让系统运行你的新程序

### 做法 A：直接改启动脚本

#### 要做什么

修改 `tools/rootfs/script`，把默认的 `eapp_write` 改成你的程序名。

#### 为什么这么做

开机后会自动运行，最适合截图。

#### 关键位置

我核对到脚本里默认这一行：

```text
/prog/host/test_eapp /prog/enclave/eapp_write
```

你可以把它改成：

```text
/prog/host/test_eapp /prog/enclave/eapp_lab12
```

### 做法 B：启动后手工执行

#### 要做什么

进入系统后手工跑：

```bash
/prog/host/test_eapp /prog/enclave/eapp_lab12
```

#### 为什么这么做

不想改开机脚本时，这种方式更直接。

## 24. Step 22：完成第二组截图

### 要做什么

截图保存：

- 你的 enclave 源码
- QEMU 中打印学号和姓名的输出

### 为什么这么做

这是题面第三部分的硬性提交项。

### 截图至少应包含

1. 源码截图
   - 文件名
   - 打印学号和姓名的代码
2. 运行截图
   - `/prog/host/test_eapp /prog/enclave/your_app`
   - 输出结果

## 25. Step 23：设计一个 agent skill

### 要做什么

写一个 skill，目标是帮助 LLM 正确生成 `Coffer enclave-side code`。

### 为什么这么做

题面 Step 4 明确要求这一项。

### 你这个 skill 至少该包含什么

1. 说明 `Coffer` 不是完整 Linux 环境
2. 说明不是所有 `syscall` 都能直接用
3. 说明 enclave code 应优先参考已有 `eapp` 样例
4. 说明需要区分：
   - enclave-side code
   - host-side launcher
5. 说明输出前最好检查：
   - 头文件
   - 可用 API
   - 是否需要 `test_eapp` 启动

### 最简 skill 结构示例

```text
name: coffer-enclave-coding
purpose: help generate enclave-side code for Coffer

rules:
- prefer existing eapp patterns
- do not assume full Linux syscall support
- separate host-side and enclave-side responsibilities
- keep enclave apps simple and static when possible
- when uncertain, inspect existing files under user_mode/src/enclave_app
```

## 26. Step 24：完成第三组截图

### 要做什么

截图保存你创建的 skill。

### 为什么这么做

题面明确要求：

- `Screenshots of the agent skill you created`

## 27. Step 25：整理 `report.md`

### 要做什么

把所有结果回填到 `report.md`。

### 为什么这么做

提交时最容易漏的是：

- prompt 原文
- 源码行号
- 截图占位
- skill 截图

所以最后必须统一检查。

## 28. 最短可执行命令汇总

```bash
cd /home/lzh/CSE5030
docker load -i /home/lzh/CSE5030/lab12/coffer.tar
docker image ls

git clone https://github.com/Compass-All/coffer.git
cd coffer
git checkout v2
git submodule update --init --recursive

# 如果导入后的镜像名不好记，先打稳定标签
docker tag <导入后的镜像名或镜像ID> coffer:lab12

cd ..
docker create --name coffer_test -it -w /root -v $(pwd)/coffer:/root/coffer --privileged coffer:lab12 /bin/bash
docker start coffer_test
docker exec -it coffer_test /bin/bash

cd /root/coffer
./setup.sh
make clean_all && make
./scripts/mkroot.sh
./scripts/run-qemu.sh | tee coffer.log

# 如果手工运行你的程序
/prog/host/test_eapp /prog/enclave/eapp_lab12
```

## 29. 最终自查清单

```text
[ ] QEMU 成功运行截图已保存
[ ] 至少选了 2 道分析题
[ ] 每道题都保存了 exact prompt
[ ] 每道题都写了 LLM answer summary
[ ] 每道题都找到了 source file 和 line number
[ ] 已写自己的 enclave application
[ ] 程序至少打印学号和姓名
[ ] 已有源码截图
[ ] 已有 QEMU 输出截图
[ ] 已创建 agent skill
[ ] 已有 skill 截图
[ ] report.md 里所有内容只围绕题面要求
```
