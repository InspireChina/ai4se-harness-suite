# 变更记录（套件）

本文件记 **整个 harness 套件** 的版本。仓库根 [`VERSION`](VERSION) 是唯一事实源，两者必须相等
（`./.agents/verify.sh` 第 13 节会检查）。

只有两个模块自带版本号，它们记的是自己的兼容面，不跟随本文件的编号：

| 模块 | 版本源 | 为什么要单独编号 |
|---|---|---|
| `agents-workflow-engine` | [`agents_workflow_engine/version.py`](agents-workflow-engine/agents_workflow_engine/version.py) + [CHANGELOG](agents-workflow-engine/CHANGELOG.md) | 引擎会被整目录复制进目标项目并有自己的预设格式代次（`__schema__`） |
| `overnight-runner` | `overnight_runner/__init__.py` 的 `__version__` | 同样是整目录复制走的运行时 |

其余模块（`agile-team-sdd`、`harness-installer`、`tool-chain-installer`、`team-workflow-guide`）
跟随套件版本。

装进目标项目后，每个模块在 `.agents/harness/<模块>.json` 留一条清单，
记着自己的版本与安装时的套件版本 —— 这是「装的是哪一版、落后多少」的机器可读答案。

## [0.4.1] - 2026-11-28

补入两项 AI 辅助研发实践：代码注释反过来管（默认自表达、只写 `why`）与复盘规则优先向 Lint/静态门禁下沉。

- **注释规范（`naming.md` 单一事实源）**：`harness-installer/templates/docs/standards/naming.md` 与 `example-project/docs/standards/naming.md` 同步新增「注释」小节（默认不写手写说明注释、禁 4 类高频噪音注释、仅保留极短 `why` 与工具/契约必需注释、改旧代码顺手清理触达块过期注释）；同步两处 `docs/standards/README.md` 索引行
- **评审与编写联动**：修正 `dev-code-review` 将「注释缺失」判为 Minor 的冲突项并补齐注释检查项；`dev-build` ① 增加 1 行注释指针减少返工；修正 `ba-write-spec` 将业务规则编号指向代码注释的旧表述，收口至 QA 覆盖矩阵
- **复盘五层防错下沉**：升级 `pm-retro` 为五层优先级（架构消除 → 类型锁死 → 自定义 Lint/静态门禁［报错指明替代、存量用 ratchet 只卡新增］ → 行为测试 → 写进文档/提示词排最后），要求新增门禁先用历史真错回放报红，并在机械锁死后反向删除对应旧文字条款
- **样例与清单同步**：以相对路径重装受影响的 `example-project` skills，同步 4 份 `.agents/harness/*.json` 清单的 `suite` 至 `0.4.1`（`overnight-runner` 自身版本保持 `0.1.0`）

## [0.4.0] - 2026-11-20

把项目准备的架构职责拆成两半：BA 立业务意图，TL 接技术架构。

- **新增 `ba-arch-plan`**（BA 组，第 27 个 skill）：起草 `docs/architecture/business/`
  的产品边界、术语基线、核心聚合、迭代规划，并给出「核心聚合 → 建议容器」交接表给 TL
- **`tl-arch-plan` 收窄到技术侧**：只管 `tech/`（C4 上下文/容器、ADR），`business/` 只读；
  容器切分依据必须是业务侧的核心聚合，而不是代码目录
- **顺序固定**：BA 先 → TL 后 —— 先画 C4 再定业务边界，图必重画
- **骨架同步**：`harness-installer` 模板里 `architecture/README.md`、`business/*.md` 的「维护：」
  与 `AGENTS.md.template` 的目录注释都改成两支 skill
- **guide**：矩阵「项目准备」拆成 BA 业务架构 / TL 技术架构两行；接入顺序、出口条件、角色手册同步；
  `flow.html` 在 BA 泳道加「业务架构意图」节点，阶段边界顺延一列
- **安装器 `--manifest-only`**：目标项目里文档已被填过、不该被 `--force` 覆盖时，用它只把
  `.agents/harness/<模块>.json` 升到当前套件版本（模板改动由人手工同步）；三个安装器同步支持
- **`--help` 修正**：`install-tools.mjs` 之前把 `//` 前缀原样打出来，且漏了 `--list`
- **指南新增 §7 仓库布局**：单仓 / 嵌套（主仓装 harness，`containers/` 用 submodule 挂业务仓，推荐）/
  并列三种形态的判据、目录长相、落地命令、五条铁律与反模式；§1.2 与 §1.3 加交叉引用。
  顺手修两处：窄屏锚点跳转被 sticky 目录条遮住（`scroll-margin-top`）、7.6 表首列逐字折行（`.nw`）；
  §1.2 里过时的「16 个流程 skill」改为 27
- **指南 §4 升级成测试策略**：`#testing` 从「测试分层与归属」两栏表扩成 **九层阶梯**
  （Lint → Code Review → 单元 → API → 研发自测 MCP 走查 → E2E → 变异测试 → 人工补测 → 冒烟），
  每层写清谁做、落在哪个 skill / 命令 / 落盘文件、不过会卡在哪；新增 4.2 变异测试
  （失败回研发自测重跑，不许登记成「已知债务」放行）、4.4 编号与追溯；
  `example-project/docs/standards/test.md` 顶部加指针
- **已知差异（本轮不做）**：`dev-self-test` 仍带 dev E2E 通道、变异测试暂无 skill 落点、
  lint 无闸门 —— 已记进计划，留待对齐

## [0.3.0] - 2026-11-20

给套件立一个版本号，并让每个模块装进目标项目时留下清单，能机器比对「装的是哪一版、差几个模块」。

- **套件版本**：新增根 `VERSION` 与本文件；`agents-workflow-engine` / `overnight-runner` 沿用各自的版本号
- **安装清单**：五个安装器都会写 `.agents/harness/<模块>.json`（`module` / `version` / `suite` / `installedAt`），
  一个模块一个文件，谁安装谁写自己那份，不需要合并
- **版本比较**：安装器发现项目里记着别的版本时在 stderr 提示；没加 `--force` 就不动清单，
  避免出现「文件跳过了、清单却升级了」
- **验证**：`verify.sh` 新增第 13 节 —— `VERSION` ↔ 本文件、`example-project` 的清单 ↔ 源码版本
- **已安装正文一致性**：第 6 节从「只比名字」改成「逐行比正文」（占位符按通配），模板改了没重装会被抓出来；
  同时补齐 `example-project` 里落后于模板的 3 个 skill（`qa-run-e2e` / `qa-write-cases` / `qa-write-manual-plan`）
- **修占位符正则**：占位符名带数字（`{{E2E_RUNNER}}` / `{{E2E_DIR}}` / `{{E2E_CASES_DIR}}`）之前不在
  `[A-Z_]+` 的覆盖范围里，残留检查与「已登记」检查都漏看它们；统一改成 `[A-Z0-9_]+`
- **修 `PATH_MODE` 未定义**：`agile-team-sdd/install.sh` 在 `PATH_MODE` 默认值之前就读了它，
  `set -u` 下直接报 unbound variable
- 模块版本：`agents-workflow-engine` 0.2.0、`overnight-runner` 0.1.0

## 0.3.0 之前

没有套件版本号。各模块的改动只记在自己的 README 与 `agents-workflow-engine/CHANGELOG.md` 里。