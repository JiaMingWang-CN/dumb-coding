# dumb-coding — 傻子编程法

> **承认人和 AI 都会犯傻：在写第一行代码之前，先把话问明白、把图纸画死。**

`dumb-coding` 是一个受 [superpowers](https://github.com/obra/superpowers) 启发、结合真实 AI 编程踩坑经验重构而成的 **Agent Skills 套件**。针对 AI 极其擅长“听半句话就开始自信瞎写三百行”以及人类提需求时常常“以为自己说清楚了、其实边界全没想”的双向痛点，将流程拆分为两个独立可直接调用、自带强硬门禁的技能：**先 `/ask-spec` 对齐并锁定 Spec，再 `/ask-spec-plan` 锁死工程蓝图**。

---

## 为什么叫“傻子编程”？

常规 Vibe Coding 默认模型和人都足够聪明；`dumb-coding` 假定只要不设防呆护栏，两边早晚都会翻车：

- **防 AI 盲问与臆造 API**：开口提问和拆解任务前强制先查代码库、调用链与依赖锁文件（Ground Before Asking），仓库里能查到的事实绝不反问用户。
- **防隐含边界与“暗度陈仓”默认**：用单步结构化提问挖出真实动机（Why）、非目标与反目标（Anti-Goals），所有 AI 自行拍板的工程默认（Builder Calls）必须显式亮明。
- **防 Plan 沦为“比源码还长的代码抄本”**：`/ask-spec-plan` 只锁定实现者无法独自决定的精确工程决策（文件边界、跨任务 `Interfaces` 契约、TDD 断言、前 5 类隐含故障模式 `Review Focus`），把具体函数体留给执行者。
- **防批准后顺手越界狂写代码**：两个技能各有 `<HARD-GATE>`——Spec 获批即停、Plan 获批并写入执行协议即停，绝不越界抢跑。

---

## 包含技能与两阶段工作流

| 技能名称 | 触发命令 | 核心定位 | 默认产物路径 |
| :--- | :--- | :--- | :--- |
| **`ask-spec`** | `/ask-spec` | 阶段 1：锚定 What & Why，消除意图与事实幻觉 | `docs/specs/YYYY-MM-DD-<topic>-design.md` |
| **`ask-spec-plan`** | `/ask-spec-plan` | 阶段 2：锚定 How（文件边界、精确接口、TDD 与隐含边界） | `docs/plans/YYYY-MM-DD-<feature-name>.md` |

```text
需求输入
  │
  ├─► 零歧义微调（改文案/色值等）──► 直接完成
  │
  └─► 非琐碎工程变更
        │
        ▼
  [阶段 1: /ask-spec] 事实接地 ─► 单步追问 ─► 方案比选 ─► (完整工程) Builder Check 盲审
        │
        ▼ 审批锁定 docs/specs/YYYY-MM-DD-<topic>-design.md (状态: 已批准)
        │
  [阶段 2: /ask-spec-plan] 二次接地 ─► 文件映射 ─► Interfaces + TDD ─► 六维自审
        │
        ▼ 审批锁定 docs/plans/YYYY-MM-DD-<feature-name>.md (状态: 已批准 + Execution Mode)
        │
  [后续执行] 当前会话或新开干净会话按 Plan 头部 Execution Mode 只读执行 + 原生任务列表追踪
```

---

## 仓库结构

本仓库遵循 [Agent Skills](https://agentskills.io) 开放标准，采用多独立技能 + 各自渐进披露结构：

```text
dumb-coding/
├── skills/
│   ├── ask-spec/
│   │   ├── SKILL.md                               # 阶段 1 独立技能（/ask-spec）：事实接地与需求规格对齐
│   │   └── references/
│   │       └── spec-and-builder-check.md          # 阶段 1 模板：Spec 标准模板与 Builder Check 盲审提示词
│   └── ask-spec-plan/
│       ├── SKILL.md                               # 阶段 2 独立技能（/ask-spec-plan）：规格驱动的契约化增量规划
│       └── references/
│           └── plan-template.md                   # 阶段 2 模板：Plan 标准模板与交接协议
├── README.md
└── .gitignore
```

---

## 安装与使用

### 安装

1. **让 AI 自动配置（推荐）**
   直接把下面这段英文提示词发给你的 AI 编程助手即可完成安装与校验：
   ```text
   Install and configure the `dumb-coding` Agent Skills (`ask-spec` and `ask-spec-plan`) from https://github.com/JiaMingWang-CN/dumb-coding for my coding agent environment.

   1. Check which skills directory this agent/IDE uses (e.g., `.agents/skills/`, `~/.agents/skills/`, or `~/.claude/skills/`). If scope isn't clear, ask me whether to install them for the current project or globally.
   2. Prefer installing via `npx skills add JiaMingWang-CN/dumb-coding` (add `-g` for global install) so both `ask-spec` and `ask-spec-plan` are installed as standalone skills and future updates can be tracked with `npx skills check` and `npx skills update`. If `npx` is unavailable, `git clone https://github.com/JiaMingWang-CN/dumb-coding.git` to a local folder (keeping `.git` so `git pull --ff-only` works) and symlink (or copy) `skills/ask-spec` and `skills/ask-spec-plan` into the target skills directory as `ask-spec/` and `ask-spec-plan/`.
   3. Verify that both `ask-spec/SKILL.md` (`name: ask-spec`, with `references/spec-and-builder-check.md`) and `ask-spec-plan/SKILL.md` (`name: ask-spec-plan`, with `references/plan-template.md`) are in place and discoverable as separate slash skills, then confirm the installed paths, how to invoke `/ask-spec` and `/ask-spec-plan`, and how to update them.
   ```
2. **通过 Skills CLI 安装（推荐，便于跟随更新）**
   ```bash
   # 项目级安装整套技能（自动安装 ask-spec 与 ask-spec-plan）
   npx skills add JiaMingWang-CN/dumb-coding
   # 或全局安装
   npx skills add JiaMingWang-CN/dumb-coding -g
   # 也可以查看或按需单装某一技能
   npx skills add JiaMingWang-CN/dumb-coding --list
   npx skills add JiaMingWang-CN/dumb-coding --skill ask-spec
   ```
3. **手动放入宿主技能目录**
   先通过 `git clone https://github.com/JiaMingWang-CN/dumb-coding.git` 克隆仓库到本地，再将 `skills/ask-spec` 与 `skills/ask-spec-plan` 分别软链接（或复制）到你所用 Agent 的技能目录中，例如：
   - 项目级：`<your-project>/.agents/skills/ask-spec/` 与 `<your-project>/.agents/skills/ask-spec-plan/`
   - 全局级：`~/.agents/skills/ask-spec/`、`~/.agents/skills/ask-spec-plan/`（或 `~/.claude/skills/` 下对应目录）

### 更新

通过 Skills CLI 安装后，可直接检查并跟随 GitHub 最新版本更新：

```bash
npx skills check    # 检查远端是否有新版本
npx skills update   # 拉取最新更新
```

若使用 `git clone` + 软链接手动安装，在克隆目录执行 `git pull --ff-only` 即可同步两个技能。

### 使用方式

- **阶段 1（对齐需求，锁定 Spec）**：直接执行 `/ask-spec` 并描述你想做什么或要改什么；Agent 会先做代码调研，再通过单步提问带你收敛并批准 `docs/specs/...-design.md`。
- **阶段 2（制定计划，锁定蓝图）**：Spec 获批后，在下一条指令中执行 `/ask-spec-plan`（可附带 `docs/specs/...-design.md` 路径）；Agent 会产出零歧义 Plan 并在你批准时一次性锁定 `Execution Mode`（`Subagent-driven` 子代理逐任务隔离驱动 / `Native + 独立终审`）。
- **开始编码**：在当前会话或新开干净会话中发送“按 `docs/plans/...md` 执行”，执行者会严格遵守文件头部的 `Execution Mode` 与只读蓝图约束推进。

---

## 致谢与贡献

- 流程思想灵感源自 [superpowers](https://github.com/obra/superpowers)（`brainstorming` 与 `writing-plans`）。
- 欢迎提交 Issue 或 PR，修改文档时请保持跨文档门禁、模板与术语口径一致。
