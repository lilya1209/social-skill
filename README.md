# 社交skill（`social-skill`）

> 中文高情商情感沟通与恋爱实战 AgentSkill —— 包含 **判断型聊天军师**（含未知场景通用心法兜底与去 AI 味硬约束）+ **演练型多轮实战陪练**（角色模拟 + 氛围分追踪 + 实时教练微提示 + 结营复盘报告）。
>
> 零代码依赖，纯 Markdown 规则包，支持 **ChatGPT / Claude Code / Cursor / Antigravity / OpenAI Codex / DeepSeek / Kimi**。

---

## 一、这个 Skill 能帮你做什么？

| 模式 | 什么时候用 | 你发什么 | AI 给你什么 |
|---|---|---|---|
| **模式 A：判断型聊天军师** | 不知道对方什么意思、拿不准怎么回、想主动开场、冷场/被软拒 | 直接贴对方的话 + 简单背景（关系阶段/前几句） | 2~3 行局势潜台词诊断 + 3 条去 AI 味、可直接复制发微信的短句 |
| **模式 B：演练型实战陪练** | 怕真实聊天发错话，想先找 AI 模拟对方练手 | 说「陪我练一下约见/冷战修复/破冰」，附对方性格 | AI 扮演对方与你多轮对练，每轮显示**氛围舒适度变化** + **教练微提示**，结束出 0–100 复盘报告 |
| **模式 C：实战复盘** | 真实发出去后收到对方回复，想知道好不好 | 发「我发了 X，她回了 Y，帮我复盘」 | 客观判定「加分 / 持平 / 翻车」、指出归因与下次避坑教训 |

---

## 二、怎么导入使用？（按你用的平台选一种）

### 方式 1：ChatGPT 网页端 / Custom GPT（零代码，10 秒搞定）

**做法 A · 做成专属 Custom GPT（推荐，可分享链接给朋友用）**：
1. 打开 ChatGPT → 左侧点 **探索 GPT（Explore GPTs）** → 右上角 **创建（Create）** → 切到 **配置（Configure）**；
2. 打开本仓库的 [GPT_INSTRUCTIONS.md](./GPT_INSTRUCTIONS.md)，复制全文粘贴到 **指令（Instructions）** 框；
3. 下载本仓库的 [GPT_KNOWLEDGE_FULL.md](./GPT_KNOWLEDGE_FULL.md)，上传到 **知识（Knowledge）**；
4. 点右上角「创建 / 发布」（选「任何拥有链接的人」即可发给任何人直接使用）。

**做法 B · 普通 ChatGPT / DeepSeek / Kimi 对话框（免建 GPT）**：
1. 新建一个对话，把 [GPT_KNOWLEDGE_FULL.md](./GPT_KNOWLEDGE_FULL.md) 直接上传为附件（或直接复制粘贴 [GPT_INSTRUCTIONS.md](./GPT_INSTRUCTIONS.md)）；
2. 发一句：`请严格按这份规则作为我的聊天军师与实战陪练教练，准备好了回复“就绪”。`
3. 随后直接开始提问或演练即可。

---

### 方式 2：Agent / IDE 平台（一行命令自动发现）

- **Claude Code（全局生效）**：
  ```bash
  git clone https://github.com/lilya1209/social-skill.git ~/.claude/skills/social-skill
  ```
- **Cursor（当前项目生效）**：
  ```bash
  mkdir -p .claude/skills && git clone https://github.com/lilya1209/social-skill.git .claude/skills/social-skill
  ```
- **Antigravity（全局生效）**：
  ```bash
  git clone https://github.com/lilya1209/social-skill.git ~/.gemini/antigravity/skills/social-skill
  ```
- **OpenAI Codex**：
  ```bash
  git clone https://github.com/lilya1209/social-skill.git ~/.codex/skills/social-skill
  ```

---

## 三、保姆级使用方法与口令速查

### 1. 用「判断型军师」怎么问效果最好？
只要提供 **「关系阶段 + 最近 2~4 句上下文 + 对方最新一句」**，AI 会自动匹配最合适的战术（未知场景自动走通用底层心法兜底）：
> 示例：`暧昧期两周，她偏慢热。我约她周六看插画展，她隔了半天回“看情况吧，周末可能有点事”，我怎么回？现在该马上回还是晚点回？`

### 2. 用「演练型陪练」怎么玩？
1. **发起对练**：说出想练的场景（`日常闲聊 / 破冰找话题 / 约出来见面 / 表达心意 / 冷战修复 / 自定义`）+ 对方性格/聊天样本 + 模式（默认**实时模式**，也可指定**复盘模式**）。
2. **每轮互动**：你直接发准备发给对方的微信话，AI 会按固定格式回复：
   - 对方自然微信回复（绝不出戏）
   - `氛围舒适度：50 → 40（-10）`（实时感知对方好感/防备变化）
   - `> 💡 教练提示：...`（仅实时模式出现，给你下一句避坑方向）
3. **演练中文快捷口令（强烈推荐直接发中文，避免在 ChatGPT 网页端撞上 `/` 快捷键菜单）**：

| 你发送的口令 | 作用 |
|---|---|
| **`给个提示`** | 暂停推进剧情，教练直接给你下一句破局方向 |
| **`换个场景`** | 切换到另一个演练场景 |
| **`结束复盘`** | 退出角色扮演，输出 0–100 综合分 + 高光表现 + 逐句改写示范 + 长期沟通心得 |

*(在 Claude Code 等命令行工具里同样兼容 `/hint`、`/switch`、`/end`。)*

---

## 四、目录结构说明

```text
social-skill/
├── SKILL.md                  # 标准 AgentSkill 总控入口（自动路由 + 去 AI 味铁律 + 演练协议）
├── README.md                 # 本使用说明书
├── GPT_INSTRUCTIONS.md       # ChatGPT Custom GPT 专用精简指令（< 8000 字）
├── GPT_KNOWLEDGE_FULL.md     # ChatGPT Knowledge / 任意大模型完整知识库合集
├── 1-distill/                # 多素材归纳 Skill 规范
├── 2-advisor/                # 判断型战术库（通用底层心法 + 5 大高频场景判断树）
├── 3-coach/                  # 演练型剧本与教练评分 Rubric
└── 4-evolve/                 # 实战复盘与 Skill 补丁规范
```

---

## 五、常见问题（FAQ）

- **Q：为什么在 ChatGPT 网页版输入 `/hint` 没反应？**
  A：ChatGPT 网页版会把 `/` 开头的输入拦截为官方工具菜单（例如变成「学习」标签）。请直接发送中文口令 **`给个提示`**、**`换个场景`**、**`结束复盘`**。
- **Q：遇到这里面没写过的新奇/复杂聊天场景能用吗？**
  A：可以。内置的 `2-advisor/core-mindset.md`（通用底层心法）会专门兜底未知场景，从情绪信号、关系阶段与边界切入现场推演，不硬套模板。
- **Q：会不会教 PUA 或油腻土味情话？**
  A：不会。全局铁律严禁 PUA 精神控制、打压、情绪勒索与油腻套路；对方明确拒绝时默认建议尊重边界、体面收手。
