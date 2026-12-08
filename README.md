# Agent Skills

一套可同时安装到 Claude Code、Codex 和 Gemini CLI 的通用编程助手技能包。

当前包含：

- `prompt-polishing`：把简短、含糊或意图不明确的提示词整理成清晰、专业的提示词。只润色提示词本身，不执行其中描述的任务。
- `code-search`：在代码库中按内容、符号、文件名或文件类型检索代码，统一使用 ripgrep；缺少 `rg` 时先安装再继续检索。

## 仓库结构

```text
.
├── .claude-plugin/
│   ├── marketplace.json   # Claude Code 插件市场清单，Codex 也可读取
│   └── plugin.json        # Claude Code 插件清单
├── .codex-plugin/
│   └── plugin.json        # Codex 插件清单
├── gemini-extension.json  # Gemini CLI 扩展清单
├── GEMINI.md              # Gemini CLI 常驻上下文
├── skills/
│   ├── prompt-polishing/
│   │   ├── SKILL.md       # 技能主指令
│   │   └── README.md
│   └── code-search/
│       └── SKILL.md       # 技能主指令
├── assets/
│   └── icon.svg
└── README.md
```

三端共用 `skills/` 目录中的技能内容，新增或修改技能时只需维护这一份文件。

## 安装

以下命令假设仓库发布在 `czshh0628/agent-skills`。如果实际用户名或仓库名不同，请同步替换命令和各个清单中的对应地址。

安装插件后会一并提供 `prompt-polishing` 和 `code-search` 两个技能。

### Claude Code

```text
/plugin marketplace add czshh0628/agent-skills
/plugin install prompt-polishing@agent-skills
```

安装完成后按需执行 `/reload-plugins`。

### Codex

```shell
codex plugin marketplace add czshh0628/agent-skills
codex plugin add prompt-polishing@agent-skills
```

Codex 会读取 `.claude-plugin/marketplace.json` 作为市场入口，并使用 `.codex-plugin/plugin.json` 中的展示信息和技能路径。

### Gemini CLI

```shell
gemini extensions install https://github.com/czshh0628/agent-skills
```

Gemini CLI 会自动发现 `skills/` 下的技能，并加载 `GEMINI.md` 作为扩展的常驻上下文。

## 使用方式

在 Claude Code、Codex 或 Gemini CLI 中调用 `prompt-polishing` 技能，然后提供需要整理的提示词。例如：

```text
用 prompt-polishing 整理这段需求：做一个登录页，要好看，支持手机，别太复杂。
```

技能只返回润色后的提示词，不会执行其中描述的任务。

需要检索代码时，直接提出查找需求即可自动触发 `code-search`。例如：

```text
在当前项目里找一下用户登录接口的实现，并定位相关测试文件。
```

技能会先确认 `ripgrep` 可用，再执行检索；缺少 `rg` 时按官方方式安装后继续。

## 本地安装

在推送到 GitHub 之前，可以直接用本地路径验证市场入口：

```text
/plugin marketplace add /path/to/agent-skills
/plugin install prompt-polishing@agent-skills
```

```shell
codex plugin marketplace add /path/to/agent-skills
codex plugin add prompt-polishing@agent-skills
```

```shell
gemini extensions install /path/to/agent-skills
```

## 发布到 GitHub

1. 在 GitHub 创建公开仓库 `agent-skills`，默认分支使用 `main`。
2. 推送本仓库全部内容。
3. 如果 GitHub 用户名、仓库名或默认分支与上方命令不一致，更新 `.claude-plugin/marketplace.json`、`.claude-plugin/plugin.json`、`.codex-plugin/plugin.json` 和本 README 中的地址。
4. 发布新版本时，同时更新市场清单和三个插件清单中的 `version`。

## 维护约定

- `skills/prompt-polishing/SKILL.md` 是技能行为的唯一来源。
- `.claude-plugin/marketplace.json`、`.claude-plugin/plugin.json`、`.codex-plugin/plugin.json` 和 `gemini-extension.json` 中的插件名称与版本保持一致。
- 新增技能时，在 `skills/` 下创建独立目录；如果仍属于当前插件，无需修改清单，只有拆成独立插件时才需要新增市场条目。
