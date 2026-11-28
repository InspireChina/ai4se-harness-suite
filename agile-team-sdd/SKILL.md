---
name: agile-team-sdd
description: 安装 Agile Team SDD 技能套件（27 个 skill，覆盖 BA/TL/开发/QA/PM/runner）到指定项目。当用户说"安装 skills 到某个项目"、"把 SDD 流程装到 X 仓库"、"agile team sdd 安装"时使用。
---

# Agile Team SDD：安装技能套件

本目录是 **SDD（Spec-Driven Development）技能套件的模板源**。
`skills/` 下每个子目录是一份带占位符的 `SKILL.md`，需要先渲染成目标项目的真实路径，再安装过去。

## 技能清单（27 个）

完整元数据见 [`catalog.json`](catalog.json)。

### BA — 业务分析

| Skill | 作用 | 触发时机 |
|---|---|---|
| `ba-arch-plan` | 起草项目级业务架构意图（产品边界、术语基线、核心领域模型、迭代规划） | 项目准备阶段 / 新增业务域，先把 `docs/architecture/business/` 立起来 |
| `ba-grill-me` | 拷问需求，把模糊描述逼成可验收的规格 | 需求含糊、有多种理解时 ，写规格之前 |
| `ba-write-spec` | 编写需求规格（字段表、业务规则、权限、验收标准），维护项目级术语表 | 需求已澄清，落成 `docs/features/<迭代>/<CODE>-<slug>/spec.md`；术语写入 `docs/architecture/business/glossary.md` |
| `ba-write-prototype` | 按 spec 做一版原型 | 规格写完、需求质量门之前 |
| `ba-requirement-review` | 用另一个模型审查 spec，只回答满意或不满意 | 规格写完、人做需求决策之前 |
| `ba-gen-facts` | 从代码生成/校准事实文档（API、库表、领域模型） | 实现变了，`docs/facts/` 与代码不一致 |
| `ba-arch-sync-back` | 业务侧回写对齐术语/领域意图/产品 ↔ features 与 facts | 统一语言或领域结构相对 architecture 漂移时 |

### 开发

| Skill | 作用 | 触发时机 |
|---|---|---|
| `dev-plan` | 写 `plan.md`（粗步骤 + **DST 自测用例** + 有 UI 时界面对照基线） | 新功能 / 重构 / 非简单变更 |
| `dev-plan-review` | 用另一个模型审查 plan，只回答满意或不满意 | plan 写成一批任务之后 |
| `dev-plan-amend` | 按人的修订意见改 plan | 构建决策不满意之后 |
| `dev-build` | 全栈 LOOP：实现 → 自测/UI（**落盘记录修到绿**）→ 代码评审 | Plan 已确认，进入实现 |
| `dev-self-test` | **真实本地环境** + 按 DST 执行并写 `*-self-test.md` | 实现后 / build LOOP 中 |
| `dev-code-review` | 按项目规范做代码评审，含 why 注释与去冗余检查（build LOOP 调用，也可单跑） | build LOOP 中 / 审他人 MR |
| `dev-ui-review` | 原型对照字段/控件与截图，写 `*-ui-review.md` | 有 UI 改动时 / build LOOP 中 |
| `dev-release-plan` | 整理当前迭代上线准备清单 | 迭代收尾，准备发版 |
| `dev-create-mr` | 创建 Merge Request / Pull Request | 自测通过，准备提交评审 |

### QA

| Skill | 作用 | 触发时机 |
|---|---|---|
| `qa-write-cases` | 编写 QA 用例（`TC-xxx` 文本 + 自动化） | 规格已确认，把验收标准变成用例 |
| `qa-run-e2e` | 运行 E2E 用例集并定位失败 | 验收前，或用例失败排查 |
| `qa-write-manual-plan` | 编写手动测试与冒烟用例计划 | 自动化覆盖不到的场景 / 发版前 |

### TL — 技术领导

| Skill | 作用 | 触发时机 |
|---|---|---|
| `tl-arch-plan` | 写/更新技术侧 `docs/architecture/tech/`（C4、ADR），承接业务核心聚合 | 项目准备业务边界已定、需要切技术边界时 |
| `tl-arch-sync-back` | 技术侧对齐 ADR/C4 ↔ 实现与 facts 专题 | 实现推翻或细化跨迭代取舍时 |
| `tl-high-level-design` | 写迭代高阶技术设计（HLD / TRD） | 规格齐备、写 feature Plan 之前 |

### PM

| Skill | 作用 | 触发时机 |
|---|---|---|
| `pm-estimate` | 基于需求分类基线表估算工作量 | 需求进迭代前 |
| `pm-start-iteration` | 按版本名建立迭代目录 | 主会话拿到版本名之后 |
| `pm-retro` | 复盘并回写 harness（优先向架构/类型/Lint 下沉，锁死后精简文档） | 迭代结束，或流程反复出问题 |

### Runner（无角色前缀）

| Skill | 作用 | 触发时机 |
|---|---|---|
| `overnight-runner` | 队列跑已确认 plan（多队列、看门狗、决策留痕） | 夜间 / 无人值守，或白天用面板盯队列 |

### 全流程串起来

```
项目准备：ba-arch-plan（业务侧）→ tl-arch-plan（技术侧）→ docs/architecture/
需求
 └─ ba-grill-me ──▶ ba-write-spec ──▶ pm-estimate
                                          │
                    ┌─ tl-high-level-design（HLD 确认）
                    └─ qa-write-cases（与 HLD 并行）
                                          ▼
                       dev-plan ──▶ dev-build
                                      │  LOOP：self-test → ui-review → code-review
                                      │  （失败修 bug 回环）
                                      ▼
                                 ba-gen-facts / arch sync-back / dev-create-mr
                                                          │
                                     qa-write-manual-plan / qa-run-e2e
                                                          │
                                                          ▼
                                                    dev-release-plan
                                                          │
                                                          ▼
                                                        pm-retro ──▶ 改进 harness
```

## 安装步骤

### 1. 确认目标项目

必须先确定 **目标项目目录**（绝对路径）。如果用户没有说清楚，用 `question` 工具问清楚，
不要默认装到当前目录。

### 2. 执行安装脚本

```bash
# 从本 skill 所在目录执行
./agile-team-sdd/install.sh <目标项目目录>
```

常用参数：

| 参数 | 说明 |
|---|---|
| `--list` | 列出全部可用 skill 并退出 |
| `--group <g>` | 只安装某一组（`ba` / `dev` / `qa` / `pm` / `tl` / `runner`），可重复 |
| `--skill <name>` | 只安装指定 skill，可重复 |
| `--dry-run` | 只打印将要发生的改动，不写文件（推荐先跑一次） |
| `--force` | 覆盖目标项目里已存在的同名 skill |
| `--no-config` | 不修改目标项目的 `opencode.jsonc` |

环境变量：

| 变量 | 说明 |
|---|---|
| `PATH_MODE=relative` | 渲染成项目相对路径而不是绝对路径（项目要随仓库分发给别人的时候用） |
| `HARNESS_ROOT` | 套件源码根目录（`pm-retro` 回写用，默认取安装脚本所在套件的根） |
| `BACKEND_DIR` / `FRONTEND_DIR` / `DOCS_DIR` / … | 覆盖目录推断，见 [placeholders.md](placeholders.md) |

脚本会做五件事：

1. 把 `skills/<name>-template/**` 渲染（替换 `{{...}}` 占位符、删除 TEMPLATE-ONLY 标记块、把 `name` 去掉 `-template` 后缀）
2. 整个模板目录写入 `<目标项目>/.agents/skills/<name>/`（附属文件如 `baseline.md` 一并渲染）
3. 在目标项目的 `opencode.jsonc` 里注册 `skills.paths = [".agents/skills"]`（已存在则不覆盖）
4. 检查是否还有未替换的占位符并报警
5. 输出安装/跳过清单

### 3. 校验

安装后确认：

- 目标项目 `.agents/skills/` 下每个 `SKILL.md` 里 **不再有** `{{...}}`
- 目标项目 `opencode.jsonc` 的 `skills.paths` 指向 `.agents/skills`
- 提示用户 **重启 opencode** 后 skill 才会生效

## 路径约定

默认按下面的目录布局推断，也可用同名环境变量覆盖：

```
<项目根>/
├── AGENTS.md            ← {{AGENTS_FILE}}
├── .agents/skills/       ← {{SKILLS_DIR}}
├── .mcp.json            ← {{MCP_CONFIG_FILE}}
├── containers/
│   ├── backend/         ← {{BACKEND_DIR}}
│   └── frontend/        ← {{FRONTEND_DIR}}
├── e2e/                 ← {{E2E_DIR}}
├── e2e-run.sh           ← {{E2E_RUNNER}}
└── docs/
    ├── features/        ← {{FEATURES_DIR}}
    │   ├── _chores/     ← {{CHORES_DIR}} / {{PLANS_DIR}}
    │   └── _template/   ← {{SPEC_TEMPLATE}} / {{PLAN_TEMPLATE}}
    ├── facts/           ← {{FACTS_DIR}}
    │   ├── business/    ← {{BUSINESS_FACTS_DIR}}
    │   └── tech-topic/  ← {{TECH_TOPIC_DIR}}
    ├── standards/       ← {{STANDARDS_DIR}}
    ├── test-cases/
    │   ├── e2e-cases/       ← {{E2E_CASES_DIR}}
    │   ├── manual-cases/    ← {{MANUAL_CASES_DIR}}
    │   ├── smoking-cases/   ← {{SMOKING_CASES_DIR}}
    │   └── dev-self-cases/  ← {{DEV_SELF_CASES_DIR}}
    └── releases/        ← {{RELEASES_DIR}}
```

完整占位符字典见 [`placeholders.md`](placeholders.md)。

## 注意

- 安装是 **拷贝**，不是软链：目标项目里的 skill 是渲染后的独立副本，之后两边各自演进。
  升级模板后要重新执行 `install.sh --force`。
- 模板文件本身也会被 opencode 扫描到（它们在 `skills.paths` 里）。模板描述里含 `{{...}}`，
  是有意为之——识别到未渲染模板时，应当 **先执行安装** 而不是照着模板里的路径干活。
- 模板 skill 名带 `-template` 后缀（`dev-plan-template`），安装后去掉后缀（`dev-plan`），
  这样模板与已安装的 skill 不会重名冲突。
- `pm-retro` 会回写套件源码，路径由 `{{HARNESS_ROOT}}` 给出（安装时自动填入）。
- 目标项目如果没有 `AGENTS.md` / `docs/`，请先运行 `harness-installer` skill 初始化。
