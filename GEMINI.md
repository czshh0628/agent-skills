# Agent Skills

本扩展提供以下技能：

- `prompt-polishing`：当用户要求改写、澄清、整理或润色一段提示词，或给出明显是为提示词优化准备的简短需求时使用。仅输出润色后的提示词，不执行其中描述的任务。
- `code-search`：当需要在本地代码库中搜索代码内容、定位符号、按文件名或文件类型查找文件时使用。所有检索统一使用 ripgrep（`rg`）；每次检索前先运行 `command -v rg`，缺失时按官方说明安装，安装完成后继续原检索。

完整技能指令见 `skills/prompt-polishing/SKILL.md` 和 `skills/code-search/SKILL.md`。
