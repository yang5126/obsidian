---
tags:
  - skill
  - obsidian
  - cli
created: 2026-06-03
---

# Obsidian 技能安装

Obsidian 仓库管理技能，通过 `obsidian-cli` 自动化仓库操作。

## 安装来源

| 来源 | 类型 |
|------|------|
| SkillHub | steipete/obsidian（下载量 101K，⭐420） |
| 本地市场 | `~/.workbuddy/skills-marketplace/skills/obsidian/` |

## 安装位置

- WorkBuddy: `~/.workbuddy/skills/obsidian/`
- Hermes: `hermes/skills/obsidian/`

## 依赖：obsidian-cli

官方 `notesmd-cli`（yakitrak/obsidian-cli，Go 编写）的 GitHub Release 下载被墙，写了 **Python 完整替代版**：

| 文件 | 路径 |
|------|------|
| Python 实现 | `~/.workbuddy/bin/obsidian-cli.py` |
| bash 包装 | `~/.workbuddy/bin/obsidian-cli` |
| CMD 包装 | `~/.workbuddy/bin/obsidian-cli.cmd` |

## 支持的命令

| 命令 | 功能 |
|------|------|
| `print-default --path-only` | 查看当前仓库路径 |
| `set-default <vault>` | 设置默认仓库 |
| `search <query>` | 按文件名搜索笔记 |
| `search-content <query>` | 搜索笔记内容 |
| `create <path> --content "..."` | 创建笔记 |
| `move <old> <new>` | 移动笔记 + 更新 wikilinks |
| `delete <path>` | 删除笔记 |

## 当前 Obsidian 仓库

- 路径: `C:\obsidian\ai`
- 笔记数: 5 篇（Home、nginx配置、3 篇技能笔记）

## 关键技术点

1. **obsidian.json 路径**：
   - Windows: `C:\Users\<user>\AppData\Roaming\obsidian\obsidian.json`
   - macOS: `~/Library/Application Support/obsidian/obsidian.json`

2. **vault 结构**：
   ```json
   {"vaults": {"<hash>": {"path": "C:\\obsidian\\ai", "open": true}}}
   ```
   - key 是随机 hash，`path` 字段才是真实路径
   - `open: true` 标记当前活跃仓库

3. **wikilinks 更新**：move 命令使用正则 `\[\[旧名(\]\]|\|)` 全文替换

## 相关笔记

- [[视频下载工具链]] — 视频下载技能生态
- [[SSE桥接实现笔记]] — SSE 桥接的踩坑经验（同样的外部依赖替代思路）
