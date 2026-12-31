# 社交skill（`social-skill`）

中文高情商情感沟通与恋爱实战 AgentSkill，包含 **判断型聊天军师**（含未知场景通用心法兜底与去 AI 味硬约束）与 **演练型多轮实战陪练**（角色模拟 + 实时教练提示 + 结营复盘报告）。

> 零代码依赖，纯 Markdown 规则包，支持 **Claude Code / Cursor / Antigravity / OpenAI Codex / ChatGPT**。

---

## 一键安装使用

### 1. Claude Code（全局生效）
```bash
git clone https://github.com/lilya1209/social-skill.git ~/.claude/skills/social-skill
```

### 2. Cursor（当前项目生效）
```bash
mkdir -p .claude/skills && git clone https://github.com/lilya1209/social-skill.git .claude/skills/social-skill
```

### 3. Antigravity（全局生效）
```bash
git clone https://github.com/lilya1209/social-skill.git ~/.gemini/antigravity/skills/social-skill
```

### 4. OpenAI Codex
```bash
git clone https://github.com/lilya1209/social-skill.git ~/.codex/skills/social-skill
```

### 5. ChatGPT / Custom GPT（零代码，10 秒上线）
- **做成自定义 GPT（推荐）**：打开 ChatGPT → **探索 GPT → 创建 (Create) → 配置 (Configure)** → 将本仓库的 [GPT_INSTRUCTIONS.md](./GPT_INSTRUCTIONS.md) 粘贴到 **指令 (Instructions)**，将 [GPT_KNOWLEDGE_FULL.md](./GPT_KNOWLEDGE_FULL.md) 上传到 **知识 (Knowledge)**，发布后即可发链接给任何人用。
- **普通 ChatGPT / Kimi / DeepSeek 对话框**：新建对话，直接上传 `GPT_KNOWLEDGE_FULL.md`（或粘贴 `GPT_INSTRUCTIONS.md`），说「请严格按这份规则作为我的聊天军师与陪练教练」即可生效。

---

## 目录结构

```text
social-skill/
├── SKILL.md                  # 标准 AgentSkill 入口（路由逻辑、去 AI 味约束、演练指令）
├── GPT_INSTRUCTIONS.md       # ChatGPT Custom GPT 专用精简指令（< 8000 字）
├── GPT_KNOWLEDGE_FULL.md     # ChatGPT Knowledge / 任意大模型完整知识库合集
├── 1-distill/                # 多素材归纳 Skill 规范
├── 2-advisor/                # 判断型战术库（通用底层心法 + 高频场景判断树）
├── 3-coach/                  # 演练型剧本与教练评分 Rubric
└── 4-evolve/                 # 实战复盘与 Skill 补丁规范
```

---

## 快速测试示例

1. **判断型 · 已知高频场景**：
   > 暧昧期，我问她周末要不要一起看展，她回「看情况吧，周末可能有点事」，怎么回？
2. **判断型 · 未知复杂场景（自动走通用底层心法）**：
   > 刚认识一周，她突然发来一句「你觉得两个人在一起最重要的是什么」，怎么回不显得像面试？
3. **演练型 · 多轮实战对练**：
   > 陪我练一下约见试探，对方性格偏慢热、喜欢猫，实时模式
   >
   > 对练中可用中文快捷口令（ChatGPT 网页端请直接用中文，免撞 `/` 快捷键）：**`给个提示`**（教练给破局提示）、**`换个场景`**（切换场景）、**`结束复盘`**（结束并出 0–100 结营复盘报告）。
