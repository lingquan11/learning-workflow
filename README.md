[English](#english) | [中文](#中文)

![Python](https://img.shields.io/badge/Python-111111?style=flat-square) ![License: MIT](https://img.shields.io/badge/License:_MIT-555555?style=flat-square)

---

## English

# learning-workflow

Shared workflow files for [cpp-matmul-performance](https://github.com/lingquan11/cpp-matmul-performance), [AI-Infra-Learning](https://github.com/lingquan11/AI-Infra-Learning), and [IC-Design-Learning](https://github.com/lingquan11/IC-Design-Learning). Rules, agent prompts, templates, and the progress checker live here and sync downstream via `sync.py`.

## Three-Lane Workflow (Plus Optional Side Practice)
| Lane | Owner | Workflow |
|---|---|---|
| Reading `Rxx` | Me | Read the assigned chapter of the campaign's primary textbook without AI chat; tell Muse `"读完 R03"` (finished R03) when done |
| Side practice `Sxx` (optional) | Me (with GPT hints if stuck) | External exercises paired with the textbook (e.g., LeetGPU, HDLBits); not counted toward progress; tell Muse `"做完 S01"` (finished S01) when done |
| Coding `Pxx` | GPT | Say `"开始写代码"` (`"start coding"`) … `"结束"` (`"end"`): coaches me with graduated hints while I write `[me]` code, runs tests, and archives |
| Hands-on `Hxx` | Muse | Say `"准备环境"` (`"prepare the environment"`) or `"做 H02"` (`"do H02"`): sets up toolchains, runs benchmarks and EDA flows, organizes data, archives results, and logs readings |

## Sync
```bash
python sync.py ../cpp-matmul-performance
python sync.py ../AI-Infra-Learning
python sync.py ../IC-Design-Learning
```
Running `sync.py` copies every shared file into the target repository and writes SHA-256 hashes to `start/WORKFLOW.lock`. Each downstream repository runs `progress.py --check` in CI, which fails if any shared file was modified directly. **Edit shared files here first, then re-sync.**

## Contents
| File | Synced to | Purpose |
|---|---|---|
| `AGENTS.md` | Repository root | Role split and trigger phrases for GPT and Muse |
| `RULES.md` | `start/RULES.md` | One-page rulebook |
| `prompts/` | `start/prompts/` | Role prompts: `coding-tutor` and `coding-archiver` (GPT); `hands-on` (Muse) |
| `templates/` | `start/templates/` | Templates for three-lane campaigns, task cards, `STATE.md`, logs, and READMEs |
| `scripts/progress.py` | `start/scripts/` | Renders README progress bars and results table; checks line budgets, relative links, status consistency, and `WORKFLOW.lock` hashes |

---

## 中文

# learning-workflow

两个学习仓库（[cpp-matmul-performance](https://github.com/lingquan11/cpp-matmul-performance)、[IC-Design-Learning](https://github.com/lingquan11/IC-Design-Learning)）共用的工作流：规则、提示词、模板和进度脚本的**唯一来源**。AI-Infra-Learning 已于 2026-11-27 退出，改作 [ai-infra-plan](https://github.com/lingquan11/ai-infra-plan) 的代码仓库。

## 三栏学习
| 栏 | 谁 | 怎么做 |
|---|---|---|
| 阅读 `Rxx` | 我自己 | 读一份主教材的章节，不和 AI 对话；读完对 Muse 说"读完 R03" |
| 支线 `Sxx` | 我自己（卡住找 GPT） | 与主教材配套的现成实践课程，选做、不计入进度；做完对 Muse 说"做完 S01" |
| 编程 `Pxx` | GPT | "开始写代码" … "结束"：带我写 `[me]` 代码，跑测试，归档 |
| 动手 `Hxx` | Muse | "准备环境" / "做 H02"：装环境、跑实验与工具、整理结果，归档；也负责记录阅读 |

## 同步
```bash
python sync.py ../cpp-matmul-performance
python sync.py ../IC-Design-Learning
```
同步会写入学习仓库的 `start/WORKFLOW.lock`；学习仓库的 CI 运行 `progress.py --check`，共享文件被直接修改时会变红。**要改共享文件，只改这里，再重新同步。**

## 内容
| 文件 | 同步到 | 作用 |
|---|---|---|
| `AGENTS.md` | 仓库根目录 | GPT 和 Muse 的分工与触发词 |
| `RULES.md` | `start/RULES.md` | 全部规则（一页） |
| `prompts/` | `start/prompts/` | coding-tutor、coding-archiver（GPT）；hands-on（Muse） |
| `templates/` | `start/templates/` | 战役（三张表）、任务卡、STATE、日志、README、实验 README |
| `scripts/progress.py` | `start/scripts/` | 首页三栏进度条与成果表；检查行数、链接、状态一致性、共享文件版本 |
