# 20261128 - 注释只写 why 与复盘规则向门禁下沉（v0.4.1）

## 背景与目标

补入两项面向 AI 辅助研发的高频工程实践，并按套件版本约定升级至 `0.4.1`：

1. **代码注释反过来管（默认自表达，只写 `why`）**：避免 AI 生成复述代码、工单/阶段编号、免责宣言、注释死代码等噪音注释污染上下文，并消除上游现有「注释缺失」「规则编号写进代码注释」的冲突表述。
2. **复盘规则优先向 Lint / 静态门禁下沉**：将 `pm-retro` 的改进流向收敛为五层优先级（架构消除 → 类型锁死 → 自定义 Lint/静态门禁与 ratchet 存量棘轮 → 行为测试 → 文档/提示词排最后），要求新增门禁用历史真错先跑红，并在机械锁死后反向删掉对应旧文字条款。

## 改动范围

- **注释唯一事实源**：`harness-installer/templates/docs/standards/naming.md`、`example-project/docs/standards/naming.md`（及两处 `docs/standards/README.md` 索引行）
- **SDD 模板联动**：`dev-code-review-template`、`dev-build-template`、`ba-write-spec-template`、`pm-retro-template`
- **索引同步**：`agile-team-sdd/catalog.json`、`agile-team-sdd/SKILL.md`、`agile-team-sdd/README.md`、根 `README.md`
- **版本与样例同步**：`VERSION`（`0.4.1`）、`CHANGELOG.md`、通过安装器同步 `example-project/.agents/skills/`（4 个已改 skill）与 `.agents/harness/*.json`（4 份清单，`overnight-runner` 自身保持 `0.1.0`）
- **明确不改**：不新增 skill 或占位符，不改 `AGENTS.md.template`、`team-workflow-guide/index.html`、`example-project` 业务代码及 `pom.xml`/`package.json`

## 验收标准

1. `dev-code-review` 不再以「注释缺失」报 Minor；普通自表达函数无注释可通过，4 类噪音注释与触达块过期注释可被指出，反直觉约束的短 `why` 注释保留。
2. `pm-retro` 明确五层下沉顺序、历史真错报红验证与锁死删旧文规则。
3. 以 `PATH_MODE=relative` 定向重装 `example-project` 受影响 skill，并以 `--manifest-only` 刷新其余 3 份清单，全量 `./.agents/verify.sh` 退出码 0，diff 零绝对路径或无关改动。
