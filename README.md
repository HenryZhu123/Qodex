# Qodex

Qodex 是面向计算机考研 408 的 AI 试题工作流，当前仓库已经合并自主命题、知识库辅助审校、单题审校、正式题库和组卷能力。Pi 是统一的 Agent 入口，各 Python 服务通过本机 HTTP 接口协作。

## 当前能力

本地前端整合测试版（独立功能分支）新增组卷表单、题库检索、上传审校和组卷历史页面。Windows 安装、隐藏输入密钥、一键启动及队友验收步骤见 [本地完整工作台说明](docs/LOCAL_WEB_TEST.zh-CN.md)。

| 模块 | 已实现能力 | Pi 工具 | 默认地址 |
| --- | --- | --- | --- |
| 自主命题 | 单选题、批量槽位命题、综合应用题、按反馈修订、通用材料驱动创作与粗需求入口、确定性自检、待审版本入队 | `question_generation` | `http://127.0.0.1:8093` |
| AI 审校 | PDF/DOC/DOCX 解析、整卷/单题审校、九类专项检查、知识库检索、题目版本修订 | `exam_checker` | `http://127.0.0.1:8091` |
| 正式题库 | 查询审校通过题目，按学科、题型、难度、知识点和关键词检索 | `question_bank` | 复用 8091 |
| 智能组卷 | 从正式题库选题、约束校验、缺题报告、相似题复核、HTML/PDF 导出、PostgreSQL 历史快照与下载 | `exam_assembly` | `http://127.0.0.1:8092` |
| Pi Agent | 注册上述内置工具并组织调用 | — | 终端交互 |

命题和审校现在使用统一的 `task_id + question_id + version`。Pi 发起一次命题时自动生成 `task_id`，同组题共享该 ID；审校任务接口按不可变版本从待审队列导入快照，PASS 后幂等写入正式题库。该链路由 Pi 显式调用，不是数据库后台自动消费。

当前边界：命题与审校通过 `task_id + question_id + version` 对齐，Pi 显式调用两个工具完成接入；链路已实测（见 [Agent 工作流](docs/agent-workflow.md)），
由 Pi 的 `qodex-workflow` 扩展（政策 + 护栏：调用预算、重复付费拦截、失败可见、入库措辞门禁、trace）驱动。
**仍未闭合**：组卷只支持四选项单选、同题型单一分值，综合题/题组/带图题不支持；审校看不到答案与评分，因此 `PASS` 不证明答案正确。
**题目质量层（“像不像真题”：超纲、计算量、考点粒度、图题/题组）属于待开工的问题 1，一行代码未改**，
见 [TASK_STATE](../TASK_STATE.md) 的「未开工：问题 1」。链路跑通不等于题目合格。

## 一键演示

首次在本机准备环境：

```bash
npm run demo:setup
```

随后编辑 `pi-coding-agent/.env`，填写模型和 MinerU 配置。真实 API Key 不得提交到 Git。

默认演示配置使用 DeepSeek 官方端点和 `deepseek-flash`。统一脚本会把该选择传给终端版 Pi 和 Assistant UI，并把 Agent 工作目录设为仓库根目录。同一份 `.env` 中的 `DEEPSEEK_API_KEY` 供 Pi 使用，`EXAM_CHECKER_*` 模型配置供审校、专项检查、修订和元数据标注使用；question-generation 与 exam-assembly 本身不直接调用模型。

以后每次演示只需在仓库根目录运行：

```bash
npm run demo
```

该命令会依次启动 PostgreSQL、执行 Alembic 迁移（包括组卷历史表）、创建命题待审表、并行启动 8091/8092/8093 三个服务，再启动内嵌完整 Pi Agent 的 Assistant UI。浏览器访问 `http://127.0.0.1:3000` 即可演示。按 `Ctrl+C` 会关闭本次命令启动的网页和 Python 服务；PostgreSQL 容器和数据卷会保留，便于下次快速启动。

辅助命令：

```bash
npm run demo:db        # 只准备 PostgreSQL、迁移和待审表
npm run demo:services  # 启动三个服务但不进入 Pi
npm run demo:status    # 查看三个后端和网页的健康状态
npm run demo:cli       # 使用终端版 Pi，而不是 Assistant UI
```

## 目录结构

```text
.
├── question_generation/                   # 自主命题、修订、验证台和待审表 SQL
├── exam_assembly_agent/                   # 组卷核心、导出和相似题逻辑
├── pi-coding-agent/
│   ├── packages/coding-agent/src/extensions/
│   │   ├── question-generation/           # Pi 命题工具
│   │   ├── exam-checker/                  # Pi 审校和题库工具
│   │   └── exam-assembly/                 # Pi 组卷工具
│   └── services/
│       ├── exam-checker/                  # 审校、题库、PostgreSQL 迁移
│       └── exam-assembly/                 # 组卷 HTTP 服务
├── scripts/                               # 根项目服务启动脚本
├── docs/                                  # 设计、接口、部署和验收文档
├── tests/                                 # 命题模块测试
└── research-assets/                       # 历史研究资料
```

根目录 `pyproject.toml` 不是启动脚本；它定义 `qodex-exam-assembly-core` Python 包，组卷 HTTP 服务依赖该包，因此需要保留。

## 环境要求

- Python 3.11 或更高版本
- Node.js 22.19.0 或更高版本
- Docker Desktop 与 Docker Compose
- PostgreSQL 客户端可选；建待审表也可以通过 Docker 内的 `psql` 完成

## 1. 安装 Python 依赖

在仓库根目录创建共享开发环境：

```bash
python3.11 -m venv .venv
source .venv/bin/activate
python -m pip install -e . -e 'pi-coding-agent/services/exam-assembly[pdf]'
python -m pip install -r question_generation/service-requirements.txt
```

exam-checker 使用自己的虚拟环境，便于现有启动脚本定位：

```bash
python3.11 -m venv pi-coding-agent/services/exam-checker/.venv
pi-coding-agent/services/exam-checker/.venv/bin/pip install -e 'pi-coding-agent/services/exam-checker[dev]'
cp pi-coding-agent/services/exam-checker/.env.example pi-coding-agent/.env
```

以上步骤已经由 `npm run demo:setup` 封装；本节保留底层命令，便于排错和手工安装。

## 2. 启动 PostgreSQL

```bash
cd pi-coding-agent
./start-exam-checker-db.sh
cd ..
```

默认连接信息：

```text
Host: 127.0.0.1
Port: 5433
Database: qodex
User: qodex
Password: qodex-local
```

为命题任务和待审队列建表：

```bash
docker compose -f pi-coding-agent/services/exam-checker/compose.yaml \
  exec -T postgres psql -U qodex -d qodex \
  < question_generation/sql/001_pending_questions.sql
docker compose -f pi-coding-agent/services/exam-checker/compose.yaml \
  exec -T postgres psql -U qodex -d qodex \
  < question_generation/sql/002_generation_tasks.sql
```

数据库结构详见 [exam-checker 数据库说明](pi-coding-agent/services/exam-checker/DATABASE.zh-CN.md)。

## 3. 启动服务

日常演示使用 `npm run demo`。以下命令用于单独启动或调试服务。

### exam-checker：8091

```bash
cd pi-coding-agent
./start-exam-checker.sh
```

脚本会读取 `pi-coding-agent/.env`、执行 Alembic 迁移，然后启动审校服务。

### question-generation：8093

```bash
source .venv/bin/activate
export QUESTION_GENERATION_DATABASE_URL='postgresql://qodex:qodex-local@127.0.0.1:5433/qodex'
./scripts/start-question-generation.sh
```

不连接数据库、只验证本地命题时，可以使用：

```bash
python -m question_generation question_generation/examples/paging.json
python -m question_generation.ui
```

本地验证台默认地址为 `http://127.0.0.1:8765/`。

### exam-assembly：8092

```bash
source .venv/bin/activate
./scripts/start-exam-assembly.sh
```

组卷服务默认通过 `http://127.0.0.1:8091` 查询正式题库，可用 `QUESTION_BANK_SERVICE_URL` 覆盖。`npm run demo` 会把 `EXAM_ASSEMBLY_DATABASE_URL` 指向同一 PostgreSQL；手工启动时也可以设置该变量，未设置时回退到 `EXAM_CHECKER_DATABASE_URL`。两者均未设置时仍可组卷，但不会保存历史。

组卷成功后，服务会把请求、报告、题目来源、学生题面、教师答案以及两份 HTML 保存为不可变快照。历史接口包括：

```text
GET /v1/exam-assembly/history
GET /v1/exam-assembly/history/{exam_id}
GET /v1/exam-assembly/history/{exam_id}/answers
GET /v1/exam-assembly/history/{exam_id}/student.html
GET /v1/exam-assembly/history/{exam_id}/answer.html
```

这些接口目前没有登录和角色鉴权，只用于监听 `127.0.0.1` 的本机教师演示。不要把 8092 公开到网络，也不要把答案接口直接提供给学生端。详细契约和限制见 [组卷历史说明](docs/ASSEMBLY_HISTORY.zh-CN.md)。

## 4. 启动 Pi

首次安装：

```bash
cd pi-coding-agent
npm ci --ignore-scripts
npm run hydrate:model-data:release
```

启动：

```bash
./pi-test.sh
```

合并后的 main 会自动注册：

- `question_generation`：`single`、`batch`、`comprehensive`、`revise`
- `exam_checker`：`review_file`、`review_document`，以及使用 `task_id` 的 `review_question`、`get_question_state`；只审校不可变版本，不创建新版本
- `question_bank`：`get_question`、`search_questions`
- `exam_assembly`：提交组卷请求并返回试卷、缺题结果和历史记录 ID；历史查询目前通过 HTTP 接口完成

## 启动 Assistant UI 前端

前端直接使用本仓库的完整 Pi SDK，因此会加载审校、题库、组卷和自主命题工具。日常演示由根目录的 `npm run demo` 统一启动；单独调试前端时运行：

```bash
cd pi-coding-agent/apps/qodex-web
npm run dev
```

浏览器打开 `http://127.0.0.1:3000`。本地服务地址和工作目录可在 `apps/qodex-web/.env.local` 中覆盖，配置示例见该目录的 `.env.example`。

## 常用检查

```bash
python -m unittest discover -s tests
python -m pytest pi-coding-agent/services/exam-checker/tests -q
python -m pytest pi-coding-agent/services/exam-assembly/tests -q

cd pi-coding-agent
npm run check
```

更多设计、接口和验收资料从 [项目开发文档](docs/README.md) 进入。Agent 开发约定见 [AGENTS.md](AGENTS.md)。

## 贡献者

- [Zhou Lu（@sebelhot）](https://github.com/sebelhot)：修复批量命题的顺序调度、按工具隔离连续失败计数，并补充工作流回归测试（[PR #2](https://github.com/HenryZhu123/Qodex/pull/2)）。
