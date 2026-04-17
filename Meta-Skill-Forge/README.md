# Meta-Skill-Forge

一个用于创建工程化 AI Skills 的元技能系统（Meta-Skill System）。

## 简介

Meta-Skill-Forge（技能锻造炉）是一个专门用于将模糊需求转化为结构化、工程化 AI Skills 的系统。它遵循 Anthropic XML 标签规范，支持生成符合不同 IDE 和 AI 编程助手要求的 Skill 项目。

## 核心特性

- **双模式生成**：支持轻量模式（模式 A）和完整模式（模式 B）
- **MemPalace 集成**：内置记忆管理系统，确保复杂 Skill 的上下文一致性
- **工程化结构**：生成的 Skills 包含完整的 references/ 知识库和结构化配置
- **状态机工作流**：清晰的状态流转确保 Skill 生成质量

## 模式说明

### 模式 A：Claude Code 专用（推荐）

生成 `CLAUDE.md` + `references/` + `mempalace.yaml`

- 使用 Anthropic XML 标签规范（`<role>` `<context>` `<workflow>` 等）
- 专为 Claude Code 的 `/init` 功能优化
- 完整支持 MemPalace 记忆管理

### 模式 B：通用 IDE 适配

生成 `SKILL.md` + `references/`

- 使用 YAML frontmatter + Markdown 格式
- 适配个人常用的 IDE（如 Qoder 等）
- **注意**：不同 IDE 的 Skill 规范可能不同，可根据目标 IDE 的要求针对性修改此模式的输出格式

## 项目结构

```
Meta-Skill-Forge/
├── CLAUDE.md              # 主 Skill 定义（本系统的核心配置）
├── references/            # 知识库
│   ├── best_practices.md  # 工程化 SKILL.md 编写规范
│   ├── mcp_tool_usage.md  # MemPalace 工具手册
│   └── ...
├── workspace/             # 生成的子 Skill 输出目录
│   └── code_optimizer/    # 示例 Skill
├── mempalace_env.ps1      # MemPalace 环境配置脚本
└── LICENSE
```

## 快速开始

### 1. 克隆仓库

```bash
git clone https://github.com/PengWan602/Meta-Skill-Forge.git
cd Meta-Skill-Forge
```

### 2. 配置 MemPalace（核心依赖）

MemPalace 是本系统的核心记忆管理组件，用于维护 Skill 生成的上下文一致性。

```powershell
# PowerShell
. .\mempalace_env.ps1
```

或手动设置环境变量：

```bash
export MEMPALACE_PALACE_PATH="/path/to/Meta-Skill-Forge"
```

### 3. 启动 MCP 服务器

```bash
python -m mempalace.mcp_server --palace "."
```

### 4. 使用 Meta-Skill-Forge

在 Claude Code 中打开本项目文件夹，系统将自动加载并显示开场白，引导你完成 Skill 创建流程。

## 工作流程

```
[INIT] → [MODE_SELECT] → [REQ_GATHER] → [CHECK_READY] → [GENERATE] → [VALIDATE] → [DONE]
   ↑           ↓              ↓              ↓              ↓            ↓         ↓
   └──────────────────────────[LOOP_BACK]←───────────────────────────────────────┘
```

1. **初始化**：加载 MemPalace，读取参考文档
2. **模式选择**：选择模式 A 或模式 B
3. **需求收集**：通过对话澄清 Skill 的功能、场景、约束
4. **就绪检查**：验证需求完整性
5. **生成 Skill**：创建文件夹结构和配置文件
6. **质量验证**：对照检查清单确保输出质量
7. **完成**：输出生成的 Skill 结构和使用说明

## 生成的 Skill 结构示例

```
workspace/my-skill/
├── CLAUDE.md              # 或 SKILL.md
├── references/
│   ├── knowledge.md       # 领域知识
│   ├── examples.md        # 使用示例
│   └── mcp_usage.md       # MCP 工具说明（完整模式）
└── mempalace.yaml         # MemPalace 配置（可选）
```

## 依赖

- Python 3.8+
- MemPalace（核心功能依赖）
- Claude Code（模式 A）或兼容的 AI 编程助手（模式 B）

## 许可证

[MIT License](LICENSE)

## 作者

[PengWan602](https://github.com/PengWan602)
