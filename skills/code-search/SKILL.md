---
name: code-search
description: 在本地代码库中按内容、符号、文件名或文件类型检索代码时使用；默认使用 ripgrep（rg），缺失时先安装并继续检索。
---

# Code Search

在本地代码库中检索代码、定位实现或查找文件。

## 适用场景

出现以下需求时直接使用本技能，无需用户显式点名：

- 搜索函数、类、变量、配置项、错误信息、日志文案等代码内容。
- 定位某个功能、接口、调用链或定义所在位置。
- 按文件名、路径或扩展名查找文件。
- 按语言或文件类型过滤后搜索。
- 统计或列出匹配文件。

不用于网页搜索、知识问答或与本地代码库无关的文件查找。

## 必须使用 ripgrep

所有检索必须使用 `rg`。禁止使用 `grep -r`、`find | grep`、`ack`、`ag`、`git grep` 或其他等价替代。

### 每次检索前检查

执行任何检索命令前，先运行：

```bash
command -v rg
```

有输出即可继续。无输出时，按环境选择官方安装方式：

```bash
# macOS / Linuxbrew
brew install ripgrep

# Debian / Ubuntu
sudo apt-get install ripgrep

# Fedora
sudo dnf install ripgrep

# Arch Linux
sudo pacman -S ripgrep

# Windows
winget install BurntSushi.ripgrep.MSVC

# 有 Rust 工具链时通用
cargo install ripgrep
```

其他平台从 [ripgrep releases](https://github.com/BurntSushi/ripgrep/releases) 下载预编译二进制并加入 `PATH`。安装说明以 [BurntSushi/ripgrep](https://github.com/BurntSushi/ripgrep#installation) 为准。

安装完成后重新运行 `command -v rg` 确认可用，然后立即执行原本的检索任务，不要只报告安装结果。若安装失败，说明失败原因和阻塞点，不要改用非 `rg` 方案。

## 常用命令

### 按内容搜索

```bash
# 递归搜索当前目录，显示行号
rg -n "createUser" .

# 限定目录
rg -n "timeout" src/ config/

# 忽略大小写、固定字符串、显示上下文
rg -n -i "retry" .
rg -n -F "a.b(c)" .
rg -n -C 3 "TODO" src/

# 只列出包含匹配的文件
rg -l "deprecated" .
```

### 按文件名查找

使用 `rg --files`，不要使用 `find`：

```bash
# 按文件名通配符查找
rg --files -g '*user*service*'

# 查找指定扩展名
rg --files -g '*.ts' -g '*.tsx'

# 在文件列表结果中继续筛选路径
rg --files | rg 'src/.*/test'
```

### 按文件类型过滤

```bash
# 只搜索 TypeScript
rg -n -t ts "fetchUser"

# 同时搜索多种扩展名
rg -n -g '*.{ts,tsx}' "fetchUser"

# 查看 rg 支持的类型名称
rg --type-list
```

## 工作习惯

- `rg` 是文本检索；定位符号时搜索其名称及定义特征，例如 `function`、`class`、`interface`、`def`。
- 先缩小范围再读取文件：优先搜索目录、扩展名和关键字符串，命中后再打开相关文件。
- 默认遵循 `.gitignore` 并跳过隐藏文件；确需搜索被忽略文件时再加 `--hidden`、`--no-ignore`。
- 需要排除生成目录时使用 `-g '!node_modules' -g '!dist'`；如果项目已正确配置 `.gitignore`，通常无需手动排除。
- 多个关键词可以拆成多次 `rg` 搜索，或使用 `-e` 组合：

```bash
rg -n -e "createUser" -e "insertUser" src/
```

- 搜索结果较多时，先用 `-l` 定位文件，再用 `-n -C` 查看命中上下文。
