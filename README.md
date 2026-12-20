# mini-project

通过可独立运行的机制实验、小型系统和开源源码对照，研究 AI 推理服务的计算、内存管理、调度与路由。

## 学习方法

每次从一个可验证的问题开始。先写最小实现，观察内部状态并检验正确性，再用实验和指定版本的开源源码分析设计取舍。

## 目录规划

| 目录 | 用途 |
| --- | --- |
| `mechanisms/` | 独立的核心机制实验 |
| `systems/` | MiniInference、MiniRouter 和 MiniRSI |
| `references/` | 本地开源参考项目 |
| `notes/` | 进度、实验数据和架构分析 |

## Windows 本地环境

使用 Python 3.11 和 PowerShell，默认在 CPU 上运行，无需模型权重。

```powershell
py -3.11 -m venv .venv
.\.venv\Scripts\python.exe -m pip install numpy pytest
.\.venv\Scripts\python.exe -B -c "import numpy, pytest; print(numpy.__version__, pytest.__version__)"
```

已有虚拟环境时可跳过创建步骤。若工作区包含 `requirements.txt`，可用 `-m pip install -r requirements.txt` 安装记录的依赖版本。
