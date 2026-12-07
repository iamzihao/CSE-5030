# Lab 12: RISC-V Trusted Execution Environment

> ID：12532588
> NAME：Li Zihao

## 1. 运行 Coffer

### 1.1 QEMU 成功运行截图

![](assets/image.png)

实验环境在 Docker 容器 `coffer_test` 中构建并运行。QEMU 成功启动后，系统自动执行 `/prog/host/test_eapp /prog/enclave/eapp_write`，日志中可以看到 enclave 被创建、载入并成功完成一次执行。

## 2. 基于 LLM 的源码分析

### 2.1 问题 1

#### 问题

What does S-mode manage? What does M-mode manage in Coffer?

#### 使用的精确提示词

Please help me understand the Coffer v2 codebase.
Question: What does S-mode manage? What does M-mode manage?

Requirements:
1. Explain the responsibilities of U-mode, S-mode, and M-mode in plain language.
2. Point me to the likely source files and functions.
3. Distinguish the Security Monitor from the Enclave Runtime.
4. If uncertain, say what should be verified in source.

#### LLM 回答摘要

In Coffer, U-mode is the enclave application layer that runs the trusted payload. S-mode mainly acts as the enclave runtime. It initializes and manages the enclave-side page pools, maps the enclave address space, loads the U-mode payload, prepares shared memory for proxied syscalls, and handles a large part of trap/syscall processing inside the enclave. M-mode mainly acts as the security monitor in OpenSBI. It initializes global enclave state, manages enclave descriptors and partition/device state, handles host-issued EBI create/enter requests, and uses PMP/LPMP to enforce host/enclave isolation.

#### 源码验证

- 源码文件：`coffer-emodules/emod_manager/boot/boot.c`；`coffer-emodules/emod_manager/trap/syscalls.c`；`coffer-opensbi/lib/sbi/ebi/sm.c`；`coffer-opensbi/lib/sbi/ebi/enclave/enclave.c`；`coffer-opensbi/lib/sbi/ebi/pmp/lpmp.c`
- 行号：`boot.c:67-77, 129-145, 223-257`；`syscalls.c:376-392, 401-486, 562-662, 749-803, 1767-1984`；`sm.c:9-35`；`enclave.c:1032-1098`；`lpmp.c:19-24, 223-244`
- 说明：`boot.c` 里能看到 S-mode 的运行时初始化流程，包括 `init_smode_page_pool()`、`map_smode_page_pool()`、`init_umode_page_pool()`、`load_elf()`、`init_shared_mem()` 和 `emod_manager_init()`。`syscalls.c` 里能看到 enclave 侧具体的代理系统调用处理函数，例如 `socket`、`bind`、`accept4`、`sendto`、`recvfrom`、`epoll_*`，以及后续把 syscall 编号分发到这些处理函数的逻辑，这支持了“S-mode 负责 enclave 内大量 syscall 处理”的判断。`sm.c` 里能看到 M-mode 初始化 enclave 描述符、partition pool、IPI 和设备状态。`enclave.c` 里能看到 `ebi_create_handler()` 和 `ebi_enter_handler()` 这两个 M-mode 处理函数，它们接收宿主机发来的 EBI 请求并切换进入 enclave。`lpmp.c` 里明确说明 LPMP 会生成逻辑 PMP 配置、维护 enclave 的逻辑 PMP 上下文，并调用底层 PMP 设置接口，这属于 M-mode 的保护逻辑。

### 2.2 问题 2

#### 问题

What is the enclave creation flow in Coffer?

#### 使用的精确提示词

Please help me understand the Coffer v2 codebase.
Question: What is the enclave creation flow?

Requirements:
1. Trace the flow from the host launcher to the monitor-side create/enter handlers.
2. Explain the roles of `create_enclave()`, `enter_enclave()`, and the relevant EBI calls.
3. Point me to the likely source files and functions.
4. If uncertain, say what should be verified in source.

#### LLM 回答摘要

The flow starts in the host launcher `test_eapp.c`. It reads the enclave payload path, calls `create_enclave()`, and then calls `enter_enclave()`. On the host side, `create_enclave()` is a thin wrapper over `__ecall_ebi_create()`. `enter_enclave()` first reads the enclave payload file into memory and then calls `__ecall_ebi_enter()` with `eid`, `argc`, `argv`, payload address, and payload size. On the M-mode side, OpenSBI receives these requests in `ebi_create_handler()` and `ebi_enter_handler()`, performs enclave creation and payload loading, and finally switches execution from the host context into the enclave context.

#### 源码验证

- 源码文件：`user_mode/src/host_app/test_eapp.c`；`user_mode/src/host_app/util/host_util.c`；`include/enclave/host_ops.h`；`coffer-opensbi/lib/sbi/ebi/enclave/enclave.c`
- 行号：`test_eapp.c:16-29`；`host_util.c:479-505`；`host_ops.h:11-37`；`enclave.c:1039-1098`
- 说明：`test_eapp.c` 展示了顶层启动顺序 `create_enclave()` → `enter_enclave()`。`host_util.c` 里能看到 `create_enclave()` 直接发起 `__ecall_ebi_create()`，而 `enter_enclave()` 会先读取 payload 文件，再发起 `__ecall_ebi_enter()`。`host_ops.h` 定义了实际的 EBI 包装函数。`enclave.c` 里能看到 `ebi_create_handler()` 和 `ebi_enter_handler()` 这两个 M-mode 处理函数，它们负责 enclave 创建和第一次进入 enclave。

## 3. 第 3 步：Enclave Application

本实验采用最小修改策略，直接基于 `user_mode/src/enclave_app/eapp_write.c` 改写默认示例程序，继续复用原有 `write()` 输出路径。修改后的程序输出内容为 `Student ID: 12532588` 和 `Name: Li Zihao`。由于 `tools/rootfs/script` 默认就会执行 `/prog/host/test_eapp /prog/enclave/eapp_write`，因此不需要额外修改启动入口。

### 3.1 Enclave application 源码截图

![](assets/image-2.png)

### 3.2 QEMU 输出截图

![](assets/image-1.png)

## 4. 第 4 步：Agent Skill

### 4.1 Skill 设计说明

- Skill 名称：`coffer-enclave-coding`
- 用途：帮助 LLM 为 Coffer 生成或审查 enclave 侧代码，并始终清楚地区分 host 侧启动逻辑与 enclave 侧 payload 逻辑
- 规则：优先参考现有示例，例如 `user_mode/src/enclave_app/eapp_write.c`
- 规则：不要默认 enclave 内部具备完整 Linux 用户态环境
- 规则：生成代码前先检查可用头文件、syscall wrapper 和 emodule 接口
- 规则：明确区分 `host app` 与 `enclave app` 的职责边界
- 规则：当需要说明运行方式时，提醒使用 `/prog/host/test_eapp`

### 4.2 你创建的 agent skill 截图

![](assets/image-3.png)
