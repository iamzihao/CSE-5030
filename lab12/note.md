# Lab 12 Coffer TEE 零基础笔记

## 1. 这次 lab 到底在做什么

这次 lab 的主线不是单纯“把一个程序跑起来”，而是把下面这条链打通：

```text
拿到 Coffer 代码
    ->
在 Docker 里编译并启动 QEMU
    ->
看到 Coffer 的 enclave 真的跑起来
    ->
理解一次 enclave 调用如何跨过 U-mode / S-mode / M-mode
    ->
自己写一个简单的 enclave application
    ->
再总结成一个 agent skill
```

你最终要做 4 件事：

1. 跑通 `Coffer`
2. 用 `LLM + 人工核对源码` 理解它的架构
3. 写一个自己的 `enclave application`
4. 设计一个能帮以后写 `Coffer enclave code` 的 agent skill

## 2. 先记住整体 ASCII 流程图

```text
Host Linux / Docker
    |
    | git clone + docker + make
    v
QEMU 启动 Coffer
    |
    | Coffer 由三层组成
    v
M-mode: Security Monitor (SM)
    |
    | 用 PMP / LPMP 做隔离
    | 负责 create / measure / attest / destroy
    v
S-mode: Enclave Runtime (RT)
    |
    | 管理 enclave 内部运行时
    | 处理一部分系统调用与内存管理
    v
U-mode: Enclave App (eapp)
    |
    | 你的可信程序
    | 例如打印学号姓名
    v
Host App 调用 /prog/host/test_eapp
    |
    | create enclave -> enter enclave
    v
eapp 在 enclave 里运行
    |
    | 需要时向上发起 ecall
    v
RT / SM 处理请求并返回
    |
    | 输出日志 + 截图 + 写报告
    v
完成提交
```

## 3. 什么是 `TEE`

`TEE = Trusted Execution Environment`，中文可以理解成“可信执行环境”。

它想解决的问题是：

- 普通操作系统不一定完全可信
- 但你希望有一小块代码和数据被重点保护
- 即使外面的 OS 出问题，这块代码和数据也尽量不被随便看见或篡改

所以 `TEE` 的核心目标就是：

- 隔离
- 保护
- 受控进入和退出

## 4. 什么是 `enclave`

`enclave` 可以理解成：

- 被 TEE 保护起来的一块“小房间”

这个“小房间”里放的是：

- 你的 `trusted code`
- 你的 `trusted data`

外面的普通 OS 不能随便读写这里面的内容。

这次 lab 里，你写的 `enclave application` 就是跑在这个“小房间”里的程序。

## 5. 什么是 `Coffer`

`Coffer` 是一个面向 `RISC-V` 的模块化 `TEE`。

它的一个关键特点是：

- 不需要自定义硬件
- 主要依赖 `RISC-V` 标准提供的 `PMP`

你可以把它理解成：

```text
不用额外魔改 CPU
只用 RISC-V 本来就有的保护机制
搭出一套 enclave 运行体系
```

## 6. 这次最重要的三层权限

题面反复强调三层：

1. `M-mode`
2. `S-mode`
3. `U-mode`

你必须先把它们区分清楚。

### 6.1 `U-mode`

`U-mode = User mode`

这层是：

- 最靠近应用程序的一层

在这次 lab 里：

- `enclave application (eapp)` 跑在 `U-mode`

也就是：

- 你写的打印学号姓名的程序，通常就在这层

### 6.2 `S-mode`

`S-mode = Supervisor mode`

你可以把它粗略理解成：

- 比用户态高一层的系统态

在 Coffer 里：

- `Enclave Runtime (RT)` 跑在 `S-mode`

它负责的事更偏运行时支持，例如：

- enclave 内部虚拟内存
- 一部分系统调用支持
- 帮 `eapp` 跟更底层打交道

### 6.3 `M-mode`

`M-mode = Machine mode`

这是 RISC-V 最高特权层。

在 Coffer 里：

- `Security Monitor (SM)` 跑在 `M-mode`

它是整个可信边界里最关键的一层，负责：

- 建 enclave
- 量测 `measure`
- 证明 `attest`
- 销毁 `destroy`
- 用 `PMP` 做内存隔离

## 7. 什么是 `Security Monitor`

`Security Monitor` 可以理解成：

- TEE 的最小可信核心

它不应该太大，因为：

- 越大越复杂
- 越复杂越难保证可信

所以它通常只做真正必须由最高权限做的事：

- 配置 `PMP`
- 管 enclave 生命周期
- 在 host / enclave 之间切换

## 8. 什么是 `Enclave Runtime`

`Enclave Runtime` 是 enclave 里的轻量运行时。

它的角色有点像：

- enclave 内部的小型 OS 支撑层

它不等于完整 Linux，但会负责一些基础能力，例如：

- 管理 enclave 内部内存
- 提供 `syscall` 支撑
- 帮应用和更底层 monitor 协作

所以这次一个很重要的区分是：

```text
M-mode 更像“安全边界管理者”
S-mode 更像“enclave 内运行时管理者”
U-mode 才是“真正的用户程序”
```

## 9. 什么是 `ecall`

`ecall` 是 RISC-V 里的环境调用指令。

你可以把它理解成：

- “我当前权限不够，我要向更高一层请求服务”

这次 lab 里它特别关键，因为跨层往往靠它。

例如：

- `U-mode` 的程序想做某件事
- 会通过 `ecall` 进入更高权限层处理

## 10. 什么是 `SBI`

`SBI = Supervisor Binary Interface`

它是 `S-mode` 和 `M-mode` 之间的一套标准接口。

你可以粗略理解成：

- `S-mode` 找 `M-mode` 办事时，双方约定的“说话方式”

题面里给的定义重点是：

- 它通过 `ecall` 连接 `S-mode` 与 `M-mode`
- 会提供 timer、IPI、硬件初始化等服务

在这次 lab 里，你要意识到：

```text
不是所有跨层调用都乱跳
很多时候是沿着 SBI 这种标准接口走
```

## 11. 什么是 `syscall`

`syscall` 是系统调用。

对零基础可以这样理解：

- 应用程序想要某种自己做不了的服务
- 就请求系统层帮它做

在普通 Linux 里，`syscall` 常常是用户态到内核态。

在这次 Coffer 里，情况更复杂，因为它多了 enclave 这层结构，所以你会看到：

- `eapp` 发起调用
- `RT` 可能先接住
- 再根据情况继续往下走到 `SM`

## 12. 什么是 `PMP`

`PMP = Physical Memory Protection`

这是这次 lab 最核心的硬件概念之一。

它的作用是：

- 控制谁能访问哪一段物理内存

你可以把它理解成：

```text
给内存区域挂门禁
不同权限层只能进自己被允许的区域
```

在 Coffer 里：

- `Security Monitor` 用 `PMP` 阻止普通 `S-mode` 去偷看 enclave 内存

这就是为什么题面说：

- 不需要自定义硬件
- 只靠标准 `PMP` 就能做出 TEE 的隔离基础

## 13. 什么是 `LPMP`

`LPMP = Logical PMP`

这是在 `PMP` 之上的一个更灵活的软件层思路。

为什么需要它？

因为真实硬件里的 `PMP` 寄存器数量有限。

但系统里可能有很多 enclave 或很多内存区域需要保护。

于是就会出现问题：

```text
想保护的区域很多
硬件门禁卡槽不够
```

`LPMP` 的思路就是：

- 在软件里维护一份更大的逻辑区域列表
- 真正用到时，再把其中一部分映射到有限的硬件 `PMP`

题面还提到：

- `LPMP` 使用 `LRU`

## 14. 什么是 `LRU`

`LRU = Least Recently Used`

意思是：

- 最近最少使用的，优先被换出去

在 `LPMP` 里你可以这样理解：

- 如果活跃 enclave 太多，超过硬件 `PMP` 数量
- 系统会优先把“最近不常用”的那项从硬件槽位里换出
- 再给当前更需要的 enclave 使用

这就像：

```text
桌上只有少量常用工具位
工具柜里还有很多备用工具
最近不用的先收回去
当前要用的再摆上来
```

## 15. enclave 生命周期是什么

题面直接提到了：

- `create`
- `measure`
- `attest`
- `destroy`

这就是 enclave 的生命周期里几个典型动作。

### 15.1 `create`

- 创建 enclave
- 分配它的基础资源

### 15.2 `measure`

- 对 enclave 内容做度量
- 你可以理解成“算一份可核对的指纹”

### 15.3 `attest`

- 证明当前 enclave 的身份或状态
- 让别人相信“它真的是那个 enclave”

### 15.4 `destroy`

- 结束 enclave
- 清理资源

## 16. “一次系统调用跨三层”是什么意思

题面让你重点理解：

```text
U-mode -> S-mode -> M-mode
```

这条链不是说每次一定都完整跨三层，而是让你学会：

- 某个调用最初从哪里发出
- 中间被哪一层接住
- 最终哪一层真正拥有处理权限

例如 `fork` 这类问题，题面就是让你沿着代码真的追踪：

```text
eapp 发起
    ->
RT 接收或封装
    ->
必要时再通过 SBI / ecall 到 SM
    ->
再返回 host 或返回 enclave
```

## 17. 什么是 `host`

这次 `host` 不是 enclave 里面的程序，而是 enclave 外面的普通环境。

你会看到：

- `/prog/host/test_eapp`

它的作用可以粗略理解成：

- 在外面创建 enclave
- 把某个 enclave payload 送进去
- 让这个 payload 开始运行

所以关系大致是：

```text
host app 在 enclave 外
eapp 在 enclave 内
host app 负责“发起运行”
```

## 18. 什么是 `eapp`

`eapp = enclave application`

就是：

- 真正跑在 enclave 里的应用程序

题面示例提到：

- `user_mode/src/enclave_app/eapp_write.c`

这是一个最简单的参考例子。它做的事很简单：

- 在 enclave 里输出一段字符串

这正好很适合作为你自己程序的起点，因为你的作业要求至少输出：

- `Student ID`
- `name`

## 19. 这次你自己的程序最少要做什么

题面给的最低要求很明确：

- 你的 enclave application 至少要打印你的 `Student ID` 和 `name`

也就是你最稳妥的最低完成形态是：

```text
基于 eapp_write.c 改一个新程序
启动后在 enclave 内打印：
12532588
Li Zihao
```

如果你愿意，还可以再加别的输出，但最低要求就是这两项。

## 20. 这次 lab 里几个真实路径要记住

基于我核对过的 `Coffer v2` 仓库，下面这些路径是真实存在的：

- `setup.sh`
- `scripts/mkroot.sh`
- `scripts/run-qemu.sh`
- `user_mode/src/enclave_app/eapp_write.c`
- `tools/rootfs/script`
- `user_mode/src/host_app/test_eapp.c`

你后面做题时，会经常围绕这些位置转。

## 21. `tools/rootfs/script` 在干什么

这个脚本可以理解成：

- Linux 启动后自动执行的一串命令

我核对到它里面默认会跑：

```text
/prog/host/test_eapp /prog/enclave/eapp_write
```

意思就是：

- 启动后默认测试 `eapp_write`

所以如果你写了自己的应用，有两种常见做法：

1. 直接改这个脚本，让它自动跑你的程序
2. 进入系统后手工执行：
   `/prog/host/test_eapp /prog/enclave/your_app`

## 22. `test_eapp` 在做什么

我核对过 `user_mode/src/host_app/test_eapp.c`，它的主线非常清楚：

```text
读取你给的 payload 路径
    ->
create_enclave()
    ->
enter_enclave(...)
```

也就是说它是“宿主侧启动器”。

你给它：

- `/prog/enclave/eapp_write`

它就会：

- 建 enclave
- 把这个 enclave 程序装进去
- 进入执行

## 23. 为什么题面要你“用 LLM，但必须人工核对”

因为这种源码理解题最容易出现的问题是：

- AI 说得很顺
- 但源码里并不是那样

所以这次题面特别强调：

- 不能只交 AI 的说法
- 必须找到真实 `source file` 和 `line number`

这一步的本质是：

```text
LLM 负责帮你加速定位
你自己负责最后验真
```

## 24. 这次报告里真正要交什么

题面要求的提交内容可以压成 4 组：

1. `Run Coffer`
   - QEMU 成功运行截图
2. `LLM-Assisted Analysis`
   - 至少选 2 个问题
   - 每题都要有 prompt、答案总结、源码验证
3. `Step 3 Enclave Application`
   - 你的 enclave 源码截图
   - QEMU 输出截图
4. `Agent Skill`
   - 你创建的 skill 截图

注意：

- 报告不是让你把所有背景知识都堆进去
- 而是只交题面明确要求的证据和答案

## 25. 这次最值得优先选的两个分析题

如果你计算机基础比较弱，我建议优先从这两题里选至少两题：

1. `What does S-mode manage? What does M-mode manage?`
2. `What is the enclave creation flow?`

原因是：

- 这两题最接近整体架构
- 比直接追 `fork` 更容易建立全局理解

如果你还想加一道，第三优先可以选：

3. `How does LPMP handle the case when the number of active enclaves exceeds the available PMP registers?`

## 26. 这次最容易混淆的地方

### 26.1 把 `TEE` 当成普通 Linux 程序

不是。

这里多了：

- enclave
- host app
- SM / RT / eapp 三层

### 26.2 把 `S-mode` 和 `M-mode` 混成一层

不是。

- `S-mode` 更偏 enclave runtime
- `M-mode` 更偏 security monitor 和硬件保护

### 26.3 以为 `PMP` 和 `LPMP` 是一回事

不是。

- `PMP` 是硬件能力
- `LPMP` 是为了绕开 `PMP` 数量有限而设计的软件逻辑层

### 26.4 以为自己只要写 `eapp` 就够了

不够。

你还得：

- 跑通环境
- 做至少两道源码分析
- 设计一个 agent skill

## 27. 最后你至少要记住的词

- `TEE`
- `enclave`
- `Coffer`
- `Security Monitor`
- `Enclave Runtime`
- `M-mode`
- `S-mode`
- `U-mode`
- `ecall`
- `SBI`
- `syscall`
- `PMP`
- `LPMP`
- `LRU`
- `host app`
- `eapp`
- `create`
- `measure`
- `attest`
- `destroy`

## 28. 最后记住的结论

- 这次 lab 的核心不是背命令，而是理解 `Coffer` 如何用 `PMP` 在 `RISC-V` 上搭出 `TEE`
- `M-mode / S-mode / U-mode` 三层分工是全局主线
- `Security Monitor` 负责安全边界，`Enclave Runtime` 负责 enclave 里的运行时，`eapp` 是你真正写的程序
- `PMP` 是硬件隔离基础，`LPMP` 是为了解决 `PMP` 槽位有限的问题
- 题目里“LLM-assisted”不等于抄 AI，而是“AI 帮你找，自己用源码核对”
- 你自己的程序最低要求就是在 enclave 内打印学号和姓名
