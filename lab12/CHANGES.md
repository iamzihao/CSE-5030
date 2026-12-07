# Change Log

## 2026-05-19

- 补充 `lab12/report.md` 第 2.1 题的 LLM 摘要，明确写出 `U-mode` 是 enclave application 层，随后重新导出 PDF。
- 删除了 `lab12/report.md` 里的最终 checklist，并把两道 `LLM-Assisted Analysis` 的“源码验证”段落改写为中文说明，随后准备重新导出 PDF。
- 将 `markdown-to-pdf` skill 的默认导出说明同步为 GitHub 风格，并把 `lab12/export-report-pdf.cjs` 改成不显式指定 CSS，从而让无参数导出默认使用 GitHub 样式；同时更新 `markdown-to-pdf` 的测试期望，避免默认样式仍指向旧的 `default-style.css`。
- 根据 `lab12.pdf` 的提交要求重新审查 `lab12/report.md`，修正第 2.1 题 `S-mode / M-mode` 分工分析中的源码验证证据：补入 `coffer-opensbi/lib/sbi/ebi/enclave/enclave.c` 作为 `EBI create/enter` 的直接依据，将 `syscalls.c` 行号改为真实的 proxied syscall handler 与 dispatch 区间，并同步修正最后自检清单中 `agent skill` 截图的勾选状态。
- 将 `lab12/report.md` 的主要章节标题、小节标题、说明文字和 `Step 4` 的 skill 描述统一改为中文；保留 `Question` 内容和 `Exact prompt` 原始英文文本，避免影响作业对提示词原样展示的要求。
- 在 `lab12/coffer-enclave-coding/` 下用 `skill-creator` 的初始化脚本生成了一个最小 skill 目录，并将其中的 `SKILL.md` 改写为可直接截图提交的正式内容；该 skill 聚焦于 `Coffer v2` 的 enclave 侧代码生成与审查，明确区分 `host app` 与 `enclave app` 的职责边界。
- 补全 `lab12/report.md` 的主要文字内容：填写两道 `LLM-Assisted Analysis`（`S-mode/M-mode` 分工与 `enclave creation flow`），补充 `Run Coffer` 与 `Step 3 Enclave Application` 的说明，并为 `Step 4 Agent Skill` 增加 skill 设计文字。当前仅保留 `agent skill` 截图位置为 `TODO`，因为目录内尚无对应截图文件。
- 将默认示例程序 [eapp_write.c](/home/lzh/CSE5030/coffer/user_mode/src/enclave_app/eapp_write.c) 的输出内容从 `Hello world from write.` 改为打印 `Student ID: 12532588` 和 `Name: Li Zihao`，沿用原有 `write()` 形式与默认启动脚本，避免新增文件和修改 rootfs 启动流程。
- 为当前 `coffer` 工作树恢复了 Git 记录的脚本可执行位，并在容器内补充 `/opt/riscv/bin` 到可执行搜索路径对应的可调用位置，修复了 `setup.sh`、`coffer-opensbi/scripts/Kconfiglib/defconfig.py` 等脚本因缺少执行权限或工具链未进入 `PATH` 导致的 `Permission denied` 与 `command not found` 问题。
- 对 `user_mode/Makefile` 做最小改动：当容器内缺少 `riscv64-linux-musl-gcc` 时，自动跳过 `musl_eapp`、`redis-7.4.1`、`zstd` 这三类附加样例的构建；同时移除 `scripts/run-qemu.sh` 中 `virtio-net-pci` 的 `failover=on` 参数，避免 QEMU 启动时触发内核 `net_failover` 相关锁警告。验证结果为：QEMU 可启动到 Linux 用户态，`/prog/host/test_eapp /prog/enclave/eapp_write` 成功打印 `Hello world from write.`。

- 重新解压新的 `coffer.zip` 后，验证发现其源码工作区仍然是 `CRLF` 行尾，不是 Linux 原生 `LF`；已对 `/home/lzh/CSE5030/coffer` 及其两个子模块中“仓库索引为 `LF`、工作区却变成 `CRLF`”的跟踪文件统一转回 `LF`，重点修复了 `setup.sh`、`scripts/run-qemu.sh` 等 Linux 下必须可直接执行的脚本。
- 对重新解压后的 `coffer` 主仓库与两个子模块执行了 Git 索引刷新与状态重建，确认主仓库关键脚本已经恢复为 `LF`；当前剩余的 Git 状态噪声主要集中在子模块目录引用以及少量 Windows 目标文件的行尾属性提示。
- 更新 `todo.md` 最前面的总说明，单独澄清 `coffer.tar`、Docker `image`、`container`、`coffer/` 源码目录、`QEMU` 之间的关系，并补一版“宿主机做什么、容器里做什么”的流程说明，避免把镜像归档和源码仓库混淆。
- 调整 `todo.md` 中与 Docker 相关的步骤：把推荐流程从手工 `docker build` 改为优先 `docker load -i /home/lzh/CSE5030/lab12/coffer.tar`，并补充给导入镜像重新 `docker tag` 后再 `docker create` 的说明；保留手工构建作为备选方案。
- 新增 `note.md`，按零基础视角整理 `Coffer TEE` 的核心概念，覆盖 `TEE`、`enclave`、`M-mode / S-mode / U-mode`、`Security Monitor`、`Enclave Runtime`、`ecall`、`SBI`、`PMP`、`LPMP`、`LRU`，并加入整体 ASCII 流程图。
- 新增 `todo.md`，按题面执行顺序拆解环境检查、Docker 构建、Coffer 编译、QEMU 运行、LLM 辅助源码分析、自定义 `enclave application` 编写与运行、`agent skill` 设计和最终提交流程；逐步说明做什么、为什么做、命令是什么、命令含义是什么。
- 新增 `report.md`，按 PDF 的最小提交要求生成中文报告模板，只保留 `Run Coffer`、至少两道 `LLM-Assisted Analysis`、`Enclave Application`、`Agent Skill` 四组必要内容，答案统一保留为 `TODO` 占位。
- 结合临时核对的 `Coffer v2` 目录，确认并写入真实存在的关键路径：`setup.sh`、`scripts/mkroot.sh`、`scripts/run-qemu.sh`、`user_mode/src/enclave_app/eapp_write.c`、`tools/rootfs/script`、`user_mode/src/host_app/test_eapp.c`。
- 记录一次子模块拉取报错复盘并写入 `todo.md`：`git submodule update --init --recursive` 可能因 `git@github.com` 的 SSH 公钥权限失败，报 `Permission denied (publickey)`；对应给出改 HTTPS URL 的解决办法。
