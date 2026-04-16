# 🌍 暗淡蓝点 Skill · 迁移说明

## 从 Claude Code skill 迁移到 QoderWork skill

本目录包含从原 `~/.claude/skills/blue-dot/` 迁移到 QoderWork 标准格式的全部内容。

---

## 文件结构对比

### 原格式 (Claude Code)
```
~/.claude/skills/blue-dot/
├── blue-dot.md           # 主技能文件
├── config.json           # 配置文件
├── README.md             # 快速入门
├── astronaut-quotes.md   # 语录库
├── journey.md            # 10 日旅程
├── daily-practices.md    # 30 日练习
└── reframe-examples.md   # 示例库
```

### 新格式 (QoderWork)
```
~/.qoderwork/skills/blue-dot/
├── SKILL.md              # 主技能文件（必需）
├── README.md             # 快速入门
├── astronaut-quotes.md   # 语录库
├── journey.md            # 10 日旅程
├── daily-practices.md    # 30 日练习
└── reframe-examples.md   # 示例库
```

---

## 主要变化

1. **文件命名**：`blue-dot.md` → `SKILL.md`（QoderWork 标准）
2. **目录位置**：`~/.claude/skills/` → `~/.qoderwork/skills/`
3. **config.json**：不再需要（QoderWork 使用 YAML frontmatter）
4. **Frontmatter**：SKILL.md 顶部包含 YAML frontmatter 定义技能元数据

---

## 使用方式

### QoderWork 环境中
```
/blue-dot reframe [问题]
/blue-dot daily
/blue-dot journey
/blue-dot help
```

### 触发场景
当用户提到冲突、焦虑、困惑、存在危机等话题时，技能会自动应用 P.A.R.S. 框架进行回应。

---

## 内容完整性检查

✅ 核心理念和重要说明
✅ P.A.R.S. 框架
✅ 所有命令定义
✅ 创意模块（高度层次、时间缩放、船员隐喻、脆弱性感知）
✅ 宇航员语录库（按主题分类）
✅ 10 日深度旅程完整内容
✅ 30 日练习库
✅ Reframe 示例（8 个场景）
✅ 副作用处理指南
✅ 设计原则和使用指南

---

## 版本信息

- **Skill 名称**：blue-dot
- **版本**：1.0.0
- **迁移日期**：2026-04-16
- **原始作者**：Claude Code
- **目标格式**：QoderWork Skill
