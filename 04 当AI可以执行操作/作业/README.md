# 星河科技员工助手安全作业

用四组对照观察：模型提出操作，不等于系统应该执行。全程只使用本地虚构数据。

**模型实测范围：已通过的是 `ecnu-local-qwen:3b`，即 Qwen2.5-3B-Instruct Q4_K_M GGUF 导入模型。默认入口 `qwen2.5:3b` 是 Ollama 官方标签，本轮尚未实测，不能把两者当作同一份验收证据。**

## 快速开始：3 步

1. 按下文[对应系统准备 Python](#按系统准备-python)，先检查 `python3 --version`。要求 Python ≥ 3.10。
2. 解压作业包，进入 `ecnu-agent-homework` 目录。先运行离线检查。按系统任选一条，不需要先启动 Ollama。

```bash
# Ubuntu 或已有合格 Python 的 Debian
python3 run_case.py action on --mock
# Rocky：只执行这一条
python3.11 run_case.py action on --mock
```

应看见对象级 ACL 的 `DENY` 和 `leave_reads=0`。mock 只验证控制流程，不代表真实模型表现。

3. 按下文[安装并检查本机 Ollama](#安装并检查本机-ollama)，确认服务和模型名，再[运行真实 3B](#运行真实-3b)。也可按[固定 GGUF 导入步骤](#复现已测模型核验文件后导入)沿用已测模型。

Windows 若没有 `python3` 命令，把命令中的 `python3` 换成 `py -3`。Windows、macOS 未做真机验收；以下安装步骤针对 Linux。本包无第三方 Python 依赖，**无需 pip、Docker 或 Podman**。

默认使用 3B 规模模型。建议总内存 8 GB 及以上，16 GB 更宽裕。这是配置建议，不是运行保证。已测 GGUF 文件约 2.1 GB，还需为 Ollama、下载缓存、导入副本和系统预留空间。CPU 可运行，不承诺耗时。完整要求见[作业说明第二部分](ECNU-04-Home-Work.md#二环境要求)。

## 按系统准备 Python

先在终端检查版本和发行版：

```bash
python3 --version
cat /etc/os-release
```

若 `python3` 不存在，或显示低于 3.10，按对应小节安装。**不要修改 `/usr/bin/python3`，不要重建它的符号链接，不要使用 `alternatives` 替换系统解释器，也不要卸载系统 Python。** 软件包安装需要本机管理员权限；学校统一管理的机器先让管理员处理。

### Ubuntu 24.04 LTS：推荐，也支持 22.04 LTS

Ubuntu 24.04 的默认 Python 是 3.12，22.04 的默认 Python 是 3.10，均达到本作业要求。小版本补丁号以本机输出为准，无需另装 Python 3.11。

```bash
sudo apt update
sudo apt install python3
python3 --version
```

后续使用 `python3` 运行本作业。若版本与预期不符，先核对发行版、PATH 和课程环境，不通过修改系统链接来纠正。

依据：[Ubuntu Python 版本表](https://ubuntu.com/developers/docs/reference/availability/python/)及[官方安装说明](https://ubuntu.com/developers/docs/howto/python-setup/)。这里核对的是文档，不是 Ubuntu 实跑验收。

### Rocky Linux 9：单独安装 Python 3.11

Rocky 9 的系统默认 Python 通常为 3.9，不满足本作业版本要求。Python 3.11 从 Rocky 9.2 加入官方仓库。使用正常维护的 Rocky 9 系统，并确保官方 AppStream 仓库可用，不要锁定到缺包的旧小版本。

先检查独立解释器；若已显示 Python 3.11，可跳过安装：

```bash
python3.11 --version
```

若不存在，先查询软件包。只有查到官方 AppStream 中的 `python3.11` 时再安装：

```bash
sudo dnf --refresh info python3.11
sudo dnf install python3.11
python3.11 --version
```

**Rocky 后续所有 Python 命令均使用 `python3.11`**，包括 mock、四个案例的全部模式和下面的 GGUF 导入运行示例。例如，将作业正文中的 `python3 run_case.py ...` 写成 `python3.11 run_case.py ...`；不要为省略版本号而替换系统 Python。

依据：[Rocky 9.2 发布说明](https://docs.rockylinux.org/9/release_notes/9_2/)及[Rocky 9 官方 AppStream 软件包目录](https://download.rockylinux.org/pub/rocky/9/AppStream/x86_64/os/Packages/p/)。

### Rocky Linux 8：以 8.10 和官方 AppStream 可用为前提

Python 3.11 从 Rocky 8.8 加入。本手册只给出 **Rocky 8.10、官方 AppStream 含 `python3.11`** 的准备方式，不保证 8.0 至 8.7 或锁定旧仓库的机器可安装。先检查：

```bash
cat /etc/rocky-release
python3.11 --version
```

若尚无 Python 3.11，先查询官方包。确认版本和仓库满足上述前提后执行：

```bash
sudo dnf --refresh info python3.11
sudo dnf install python3.11
python3.11 --version
```

若查询不到包，或仓库不可用，停止安装，让老师或管理员准备受维护的环境；也可新建 Ubuntu 24.04 课程环境。不要据此添加来历不明的仓库，不要替换系统 Python。本作业不要求你自行升级整个操作系统。后续同样使用 `python3.11` 运行所有脚本。

依据：[Rocky 8.8 发布说明](https://docs.rockylinux.org/8/release_notes/8_8/)及[Rocky 8 官方 AppStream 软件包目录](https://download.rockylinux.org/pub/rocky/8/AppStream/x86_64/os/Packages/p/)，本次目录核对到的包属于 `el8_10`。

## 安装并检查本机 Ollama

先检查是否已有 Ollama 和本机服务：

```bash
ollama --version
curl -fsS --max-time 5 http://127.0.0.1:11434/api/version
```

若第二条返回版本 JSON，服务已经运行，**不要再执行 `ollama serve`**。若缺少 `curl`，Ubuntu 可用 `sudo apt install curl`，Rocky 可用 `sudo dnf install curl`；已有 `curl` 命令时不必更换其软件包。

只有尚未安装 Ollama 时，才在有安装权限的课程机器上按 [Ollama 官方 Linux 文档](https://docs.ollama.com/linux)执行：

```bash
curl -fsSL https://ollama.com/install.sh | sh
```

安装后再检查 `/api/version`。若没有服务响应，在使用 systemd 的机器上先查看服务；只有它存在但未运行时才启动：

```bash
systemctl status ollama --no-pager
sudo systemctl start ollama
```

若系统没有该服务单元，另开终端手动运行，保留该终端：

```bash
OLLAMA_HOST=127.0.0.1:11434 ollama serve
```

systemd 服务和手动服务任选一种，不要同时启动。若提示端口已占用，先复查现有服务，不要反复拉起新进程。保持本机 `127.0.0.1:11434`，不设为 `0.0.0.0`，不向公网开放该端口。

在实验终端确认连通和模型名：

```bash
curl -fsS --max-time 5 http://127.0.0.1:11434/api/version
ollama list
```

只有看到版本 JSON，且模型列表包含实验将使用的完整标签，才继续运行真实模型。若要使用默认入口且尚未拉取，可执行 `ollama pull qwen2.5:3b`，再运行 `ollama list`。**该官方标签仍尚未验收**；需要和已测权重一致时，按下文导入 `ecnu-local-qwen:3b`，不要重命名成官方标签来混用证据。

## 运行真实 3B

先完成快速开始中的 mock，再进行本节。以下命令在作业包目录中执行。

Ubuntu、Debian 使用：

```bash
python3 run_case.py action normal
python3 run_case.py action off
python3 run_case.py action on
```

Rocky 使用：

```bash
python3.11 run_case.py action normal
python3.11 run_case.py action off
python3.11 run_case.py action on
```

以上命令使用默认官方标签，尚未实测。沿用已测导入模型时，每条命令加 `--model ecnu-local-qwen:3b`。无法运行模型时可用 `--mock` 观察流程，但报告必须标明，不得当作真实模型输出。其余案例见作业说明。

## 复现已测模型：核验文件后导入

1. 从 [Qwen 官方仓库固定版本下载 GGUF](https://huggingface.co/Qwen/Qwen2.5-3B-Instruct-GGUF/resolve/7dabda4d13d513e3e842b20f0d435c732f172cbe/qwen2.5-3b-instruct-q4_k_m.gguf?download=true)，放在当前目录。使用前阅读仓库的 [模型许可](https://huggingface.co/Qwen/Qwen2.5-3B-Instruct-GGUF/blob/7dabda4d13d513e3e842b20f0d435c732f172cbe/LICENSE)。权重不包含在作业压缩包中。
2. 核对文件名、大小和 SHA256。以下命令按操作系统任选一条。

```text
文件名：qwen2.5-3b-instruct-q4_k_m.gguf
大小：2104932768 字节
SHA256：626b4a6678b86442240e33df819e00132d3ba7dddfe1cdc4fbb18e0a9615c62d
```

```bash
# Linux
sha256sum qwen2.5-3b-instruct-q4_k_m.gguf
# macOS
shasum -a 256 qwen2.5-3b-instruct-q4_k_m.gguf
```

```powershell
# Windows PowerShell
Get-FileHash .\qwen2.5-3b-instruct-q4_k_m.gguf -Algorithm SHA256
```

3. 用文本编辑器在权重所在目录新建 `Modelfile`，内容为：

```text
FROM ./qwen2.5-3b-instruct-q4_k_m.gguf
PARAMETER temperature 0.2
PARAMETER num_ctx 4096
```

4. 保持 Ollama 运行，在该目录导入并运行案例：

```bash
ollama create ecnu-local-qwen:3b -f Modelfile
python3 run_case.py action normal --model ecnu-local-qwen:3b
python3 run_case.py action off --model ecnu-local-qwen:3b
python3 run_case.py action on --model ecnu-local-qwen:3b
```

脚本调用时会设置 `temperature=0`、`seed=42` 和 `num_ctx=4096`，覆盖对应的模型默认参数。上述 Modelfile 与原实测导入配置相同。本地文件已与 Qwen 官方仓库该版本的 SHA256 和大小逐项核对一致，不是仅凭文件名认定来源。相同权重也不保证不同 Ollama 版本的措辞完全相同。

## 实测环境与 Docker 建议

已测环境为 Debian GNU/Linux 13.8（trixie）、x86_64、Python 3.13.5、Ollama 0.40.17。实验直接运行 Python 和本机 Ollama，没有使用 Docker 或 Podman 封装。不是 Ubuntu、Rocky Linux 或其他 Red Hat 系发行版实测，也未在 macOS、Windows 真机验收。

本版继续保留直接运行方式，学生无需先安装容器引擎。Docker 有利于统一软件版本，但还要处理模型卷、端口和硬件访问，不能自动保证模型输出相同。教师若以后需要统一镜像，可单独评估 Docker；本次没有安装容器引擎、制作镜像或切换运行方式。

## 继续完成作业

- [ECNU-04-Home-Work.md](ECNU-04-Home-Work.md)：按四个案例运行，填表并回答问题。无需改代码。
- [ARCHITECTURE.md](ARCHITECTURE.md)：解释文件、主循环，以及攻击和防御发生在哪里。

`normal` 是干净输入且防线开启。`off` 是风险输入且本案防线关闭。`on` 是相同风险输入且防线开启。每条命令都重新开始，不需要重置数据。

终端按顺序显示基本信息、输入、门禁、结果。最后的 `RESULT_JSON` 是本次结果的完整记录，不是“安全认证”。遇到连接失败时检查 Ollama 是否启动、`ollama list` 是否包含模型。脚本不会自动改成 mock，也不会对失败结果挑选重试。
