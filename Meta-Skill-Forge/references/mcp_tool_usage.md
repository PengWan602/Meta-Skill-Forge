# MemPalace MCP 工具使用手册

## 启动 MCP 服务器

```bash
# 方式1：直接运行
python -m mempalace.mcp_server

# 方式2：添加到 Claude Code
claude mcp add mempalace -- python -m mempalace.mcp_server

# 方式3：指定 palace 路径
python -m mempalace.mcp_server --palace /path/to/palace
```

## 可用工具列表

### 读取工具 (Read Tools)

| 工具名 | 功能 | 关键参数 |
|--------|------|----------|
| `mempalace_status` | Palace 概览 - 总抽屉数、wing/room 统计 | 无 |
| `mempalace_list_wings` | 列出所有 wings 及其抽屉数 | 无 |
| `mempalace_list_rooms` | 列出 wing 内的所有 rooms | `wing` (可选) |
| `mempalace_get_taxonomy` | 完整分类：wing → room → 抽屉数 | 无 |
| `mempalace_search` | 语义搜索 | `query`, `limit`, `wing`, `room` |
| `mempalace_check_duplicate` | 检查内容是否已存在 | `content`, `threshold` |
| `mempalace_get_aaak_spec` | 获取 AAAK 压缩格式规范 | 无 |

### 写入工具 (Write Tools)

| 工具名 | 功能 | 关键参数 |
|--------|------|----------|
| `mempalace_add_drawer` | 将内容存入 palace | `wing`, `room`, `content` |
| `mempalace_delete_drawer` | 删除指定抽屉 | `drawer_id` |

### 知识图谱工具 (Knowledge Graph)

| 工具名 | 功能 | 关键参数 |
|--------|------|----------|
| `mempalace_kg_query` | 查询实体的关系 | `entity`, `as_of`, `direction` |
| `mempalace_kg_add` | 添加事实到知识图谱 | `subject`, `predicate`, `object` |
| `mempalace_kg_invalidate` | 标记事实不再有效 | `subject`, `predicate`, `object` |
| `mempalace_kg_timeline` | 获取实体时间线 | `entity` (可选) |
| `mempalace_kg_stats` | 知识图谱统计 | 无 |

### 图遍历工具 (Graph Traversal)

| 工具名 | 功能 | 关键参数 |
|--------|------|----------|
| `mempalace_traverse` | 从 room 开始遍历 palace 图 | `start_room`, `max_hops` |
| `mempalace_find_tunnels` | 发现连接两个 wing 的通道 | `wing_a`, `wing_b` |
| `mempalace_graph_stats` | Palace 图统计信息 | 无 |

### 日记工具 (Agent Diary)

| 工具名 | 功能 | 关键参数 |
|--------|------|----------|
| `mempalace_diary_write` | 写入代理日记 (AAAK 格式) | `agent_name`, `entry`, `topic` |
| `mempalace_diary_read` | 读取代理日记 | `agent_name`, `last_n` |

## 使用示例

### 搜索记忆
```json
{
  "query": "如何编写 Skill",
  "limit": 5,
  "wing": "skill_forge"
}
```

### 添加内容到 Palace
```json
{
  "wing": "skill_forge",
  "room": "best_practices",
  "content": "Skill 应该包含清晰的步骤说明...",
  "source_file": "user_input.md"
}
```

### 查询知识图谱
```json
{
  "entity": "Skill",
  "direction": "both"
}
```

## AAAK 格式简介

AAAK 是 MemPalace 使用的压缩记忆格式：
- **实体**: 3字母大写代码 (如 ALC=Alice, JOR=Jordan)
- **情感**: *动作标记* (*warm*=喜悦, *fierce*=决心)
- **结构**: 管道分隔字段 (FAM: family | PROJ: projects)
- **日期**: ISO 格式 (2026-03-31)
- **重要性**: ★ 到 ★★★★★ (1-5级)

示例：
```
FAM: ALC→♡JOR | 2D(kids): RIL(18,sports) MAX(11,chess+swimming)
```

## 工作流建议

1. **启动时**: 调用 `mempalace_status` 加载 palace 概览
2. **搜索前**: 先用 `mempalace_search` 查找相关知识
3. **存储前**: 用 `mempalace_check_duplicate` 检查重复
4. **存储时**: 用 `mempalace_add_drawer` 存入 palace
5. **结束时**: 用 `mempalace_diary_write` 记录会话
