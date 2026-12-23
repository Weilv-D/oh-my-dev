# oh-my-dev

一个面向软件开发与工程任务的 agent 技能，约定指令解析、推进与止损、规范与冻结边界、并行会话与交接、现行态文档、对抗性验证、审查复核及界面视觉交付标准。

- `SKILL.md`：核心协作规则与高频短指令映射。
- `references/review-and-handoff.md`：双轨审查、修复-复核循环与无历史交接提示词模板。
- `references/ui-and-visual-qa.md`：界面、多端响应式与程序化视觉资产的交付与验收规则。

## 安装

克隆到任一技能目录即可，例如：

```sh
git clone https://github.com/Weilv-D/oh-my-dev ~/.agents/skills/oh-my-dev
```

安装后在开发任务中按技能触发规则加载。
