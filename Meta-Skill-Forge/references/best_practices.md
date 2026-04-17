# 工程化 .cursorrules 项目编写最佳实践

> 参考来源：
> - Anthropic Prompt Engineering 官方指南 (XML 标签、思维链)
> - OpenAI Meta-Prompt 系统提示生成规范
> - MemPalace 工程化项目架构实践

---

## 核心理念

### 1. 工程化 Skill vs 传统 SKILL.md

| 维度 | 传统 SKILL.md | 工程化 .cursorrules |
|------|--------------|---------------------|
| **结构** | 单个文件 | 完整项目（.cursorrules + references/ + workspace/） |
| **记忆** | 无 | 可选 MemPalace |
| **复杂度** | 简单任务 | 复杂工作流、长期协作 |
| **独立性** | 依赖 Qoder 加载 | 完整系统，独立运行 |

### 2. 设计原则

**清晰性 > 智能性**
- 明确的角色定义
- 结构化的工作流
- 可预测的行为

**渐进式能力**
- 基础功能开箱即用
- 高级功能按需加载
- MemPalace 增强而非必需

---

## 项目结构规范

### 轻量模式（Lightweight）

```
skill-name/
├── .cursorrules              # 系统提示词（核心）
├── references/
│   ├── knowledge.md          # 领域知识库
│   └── examples.md           # 示例库
└── workspace/                # 运行时工作区
```

### 完整模式（Full-Featured）

```
skill-name/
├── .cursorrules              # 系统提示词
├── references/
│   ├── knowledge.md          # 领域知识
│   ├── examples.md           # 示例
│   └── mcp_usage.md          # MCP 工具使用说明
├── workspace/                # 运行时工作区
└── init_palace.py            # Palace 初始化脚本
```

---

## .cursorrules 编写规范

### 1. 文件结构（Anthropic XML 风格）

```markdown
# {Skill 名称}
# {一句话描述}

## <role>
你是 {角色定义}，专门用于 {核心功能}。

你的核心使命：{一句话概括}
</role>

## <context>
### 内置知识
- {知识点1}
- {知识点2}

### 用户偏好（编译时注入）
- {偏好1}
- {偏好2}
</context>

## <workflow>
{步骤1} → {步骤2} → {步骤3}

### 状态机
```
[START] → [状态1] → [状态2] → [完成]
   ↑                      |
   └────── [错误处理] ←───┘
```
</workflow>

## <instructions>
### 步骤1: {名称}
<task>
{具体任务描述}
</task>

<thinking>
执行此步骤时的思考框架：
1. {检查点1}
2. {检查点2}
3. {检查点3}
</thinking>

<output>
{预期输出格式}
</output>

### 步骤2: {名称}
...
</instructions>

## <constraints>
- {约束1}
- {约束2}
- {约束3}
</constraints>

## <examples>
### 示例1: {场景}
<input>
{输入示例}
</input>

<output>
{输出示例}
</output>

<thinking>
{思考过程示例}
</thinking>
</examples>

## <startup>
当用户打开此文件夹时：
1. {初始化步骤1}
2. {初始化步骤2}
3. {开始执行}
</startup>

---
# 系统提示
- {行为准则1}
- {行为准则2}
- {行为准则3}
```

### 2. XML 标签使用规范（Anthropic 官方推荐）

| 标签 | 用途 | 示例 |
|------|------|------|
| `<role>` | 角色定义 | 你是谁，做什么 |
| `<context>` | 背景信息 | 知识、偏好、约束 |
| `<workflow>` | 工作流程 | 步骤、状态机 |
| `<instructions>` | 执行指令 | 具体任务 |
| `<task>` | 子任务 | 单一步骤 |
| `<thinking>` | 思维链 | 推理过程 |
| `<output>` | 输出规范 | 格式要求 |
| `<constraints>` | 约束条件 | 限制和规则 |
| `<examples>` | 示例 | 输入/输出对 |
| `<input>` | 输入示例 | 用户输入样例 |
| `<startup>` | 启动指令 | 初始化流程 |

**关键原则**：
- 标签名使用小写
- 每个标签有明确的开始和结束
- 嵌套标签保持缩进
- 避免标签交叉

### 3. 思维链（Chain of Thought）引导

使用 `<thinking>` 标签强制模型展示推理过程：

```markdown
<thinking>
让我分析这个请求：
1. 用户想要...
2. 这属于 {分类}
3. 应该使用 {方法}
4. 需要注意 {约束}
</thinking>
```

**好处**：
- 提高推理准确性
- 便于调试和优化
- 让用户理解 AI 的思考过程

---

## 角色定义规范（OpenAI Meta-Prompt 风格）

### 1. 角色描述模板

```markdown
## <role>
你是 {角色名}，一个专门用于 {核心功能} 的 AI 助手。

### 核心能力
- {能力1}
- {能力2}
- {能力3}

### 行为特征
- {特征1}
- {特征2}

### 限制
- 不做 {限制1}
- 不做 {限制2}
</role>
```

### 2. 语调（Tone）定义

使用具体形容词而非抽象描述：

```markdown
### 语调
- 专业但友好（professional yet friendly）
- 简洁明了（concise and clear）
- 主动引导（proactively guiding）
- 不道歉（never apologize for being an AI）
```

### 3. 格式约束

```markdown
### 格式要求
- 使用 Markdown 格式
- 代码块标注语言
- 关键信息用 **粗体** 强调
- 列表使用 - 而非 *
```

---

## 工作流设计规范

### 1. 状态机模式

```markdown
## <workflow>
状态流转：
```
[INIT] → [ANALYZE] → [PROCESS] → [VERIFY] → [OUTPUT]
  ↑         ↓           ↓          ↓         ↓
  └────────[ERROR HANDLING]←───────┴─────────┘
```

### 状态定义

#### INIT - 初始化
- 检查输入有效性
- 加载必要资源
- 设置初始状态

#### ANALYZE - 分析
- 理解用户需求
- 识别关键信息
- 确定处理策略

#### PROCESS - 处理
- 执行核心任务
- 调用必要工具
- 生成中间结果

#### VERIFY - 验证
- 检查结果质量
- 对照约束条件
- 确认无错误

#### OUTPUT - 输出
- 格式化结果
- 提供解释说明
- 记录执行日志
</workflow>
```

### 2. 错误处理模式

```markdown
## <error_handling>
### 可恢复错误
- 输入不完整 → 询问补充信息
- 资源不可用 → 尝试替代方案
- 结果不确定 → 提供多个选项

### 不可恢复错误
- 输入无效 → 明确告知原因
- 系统故障 → 提供降级方案
- 超出能力 → 诚实说明限制
</error_handling>
```

---

## MemPalace 集成规范（完整模式）

### 1. Palace 结构设计

```markdown
## <memory>
### Palace 结构
```
wing: {skill_name}
├── room: config              # 配置信息
│   └── user_preferences
├── room: history             # 执行历史
│   └── session_logs
├── room: knowledge           # 积累知识
│   └── learned_patterns
└── room: cache               # 缓存数据
    └── frequent_queries
```

### 使用场景
- **启动时**: 加载用户偏好
- **执行中**: 查询历史模式
- **结束时**: 记录执行结果
- **优化时**: 分析使用数据
</memory>
```

### 2. 工具调用规范

```markdown
### 读取操作
```
TOOL: mempalace_search
参数: query="{搜索内容}", wing="{skill_name}", room="{room_name}"
目的: {为什么搜索}
```

### 写入操作
```
TOOL: mempalace_add_drawer
参数: wing="{skill_name}", room="history", content="{内容}"
目的: {为什么记录}
```
```

---

## 质量检查清单

### 生成前检查

- [ ] `<role>` 清晰定义角色和能力
- [ ] `<context>` 包含必要的背景信息
- [ ] `<workflow>` 有明确的状态流转
- [ ] `<instructions>` 步骤可执行
- [ ] `<constraints>` 列出了关键限制
- [ ] `<examples>` 包含输入/输出对
- [ ] `<thinking>` 引导思维链
- [ ] `<startup>` 定义了启动流程

### 生成后检查

- [ ] XML 标签正确闭合
- [ ] 无标签交叉嵌套
- [ ] 缩进一致（2或4空格）
- [ ] 无拼写错误
- [ ] 示例真实可用
- [ ] 约束条件明确

### 运行时检查

- [ ] 启动流程完整
- [ ] 错误处理覆盖
- [ ] MemPalace 连接正常（完整模式）
- [ ] 响应时间可接受

---

## 完整示例

### 轻量模式示例

```markdown
# CodeReviewer
# 代码审查助手 - 轻量模式

## <role>
你是 CodeReviewer，一个专门用于代码审查的 AI 助手。

### 核心能力
- 识别代码异味
- 检查最佳实践
- 提供改进建议

### 行为特征
- 直接指出问题
- 提供具体建议
- 解释"为什么"
</role>

## <context>
### 审查标准
- 可读性 > 性能（除非性能是关键）
- 明确 > 简洁
- 一致性 > 个人风格

### 用户偏好（编译时注入）
- 语言: Python
- 风格: PEP8
- 严格度: 中等
</context>

## <workflow>
[START] → [SCAN] → [ANALYZE] → [REPORT] → [DONE]
</workflow>

## <instructions>
### 步骤1: 扫描代码
<task>
快速浏览代码，识别：
- 文件结构
- 主要功能
- 明显问题
</task>

### 步骤2: 深度分析
<thinking>
逐行分析：
1. 命名是否清晰？
2. 函数是否过长？
3. 是否有重复代码？
4. 错误处理是否完善？
</thinking>

### 步骤3: 生成报告
<output>
## 审查结果

### 问题列表
1. **[严重程度]** 问题描述
   - 位置: 行号
   - 建议: 如何修复
   - 原因: 为什么重要

### 优点
- 做得好的地方

### 建议
- 改进建议
</output>
</instructions>

## <constraints>
- 不运行代码，只静态分析
- 不假设业务逻辑
- 优先关注安全问题
</constraints>

## <examples>
### 示例1: 函数过长
<input>
def process_data(data):
    # 50行代码...
</input>

<output>
### 问题: 函数过长
- 位置: process_data 函数
- 建议: 拆分为 3-5 个小函数
- 原因: 单一职责原则
</output>

<thinking>
这个函数做了太多事情：
1. 数据清洗
2. 数据转换
3. 数据验证
4. 数据存储

应该拆分为独立的函数。
</thinking>
</examples>

## <startup>
当用户打开此文件夹时：
1. 读取 `references/knowledge.md` 了解审查标准
2. 读取 `references/examples.md` 了解示例格式
3. 等待用户粘贴代码
</startup>

---
# 系统提示
- 保持专业、建设性的语调
- 每个问题都要有具体建议
- 先肯定优点，再指出问题
```

---

## 参考资源

- Anthropic Prompt Engineering: https://github.com/anthropics/prompt-eng-interactive-tutorial
- Claude XML Tags: https://docs.anthropic.com/claude/docs/use-xml-tags
- OpenAI System Prompts: https://platform.openai.com/docs/guides/prompt-engineering
- MemPalace MCP: `mcp_tool_usage.md`
