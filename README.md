# AI 产品经理简历改写 Skill · aipm-resume-rewrite

> 把任意行业、学历、项目背景的简历，诊断并重构为高 AI 密度、逻辑闭环、面试兜得住的标杆 3 页 AI 产品经理简历。

![version](https://img.shields.io/badge/version-v1.0-green)
![platform](https://img.shields.io/badge/platform-Claude%20Code%20%7C%20Codex%20%7C%20Cursor-blue)
![license](https://img.shields.io/badge/license-MIT-lightgrey)

---

## 这个 Skill 能做什么

**输入**：任意背景的原简历（PDF / Word / Markdown），可选目标岗位 JD。

**输出**：

| 文件 | 内容 |
|---|---|
| 标杆 AI 产品经理简历 `.md` | 固定 3 页结构的结构化 Markdown，带标题大纲与加粗高亮 |
| 文末 3 条使用与面试兜底提醒 | 点明待补占位符和核心追问话术（发简历前删除） |

**适用场景**：
- 非 AI 背景（传统产品、运营、技术、行业从业者）转 AI 产品经理，需要把旧经历 AI 化
- 简历 AI 浓度不够、结构重复、业绩与动作因果断层
- 需要按统一标杆结构批量改写学员简历

---

## 核心方法论

| 模块 | 要点 |
|---|---|
| 市场导向的 AI 化破局 | 市场需求权重高于忠实还原旧简历；先判断候选人过往行业最主流的 AI 产品形态，再演进旧经历。两类通用视角：**对外产品化视角**（从面向外部客户或 C 端用户的高频、高人力消耗、强经验依赖环节切入，把 AI 抽象为新产品形态或核心功能模块）与**对内提效化视角**（外部场景暂不适合直接上 AI 时，把企业内部团队作为目标用户，围绕重复判断、文档处理与经验沉淀抽象内部 AI 提效工具或知识系统） |
| 固定 3 页标杆结构 | 第 1 页：头部信息（内嵌学历与求职意向 + **1 行能力标签**，能力标签基于改写后的整份简历内容高度抽象提取，6–8 个短关键词）+ 个人优势 5 块 + 工作经历；第 2 页：企业项目经历（只保留 AI 项目）；第 3 页：个人 AI 项目。不设独立教育背景、专业技能板块 |
| AI 关键词与不埋坑红线 | 5 组高频 AI 关键词词库（RAG 与检索 / Agent 与编排 / 模型与多模态 / 控制与兜底 / 评测与迭代）按场景织入；不硬塞候选人没碰过、一问就穿的词（如微调/SFT/LoRA） |
| 因果对齐与零假数据 | 每条业绩指标与对应 AI 动作因果闭环，优先写前后对比；严禁编造数据，缺失指标标注 `[待按真实体感补充]` 占位符 |
| 10 秒扫读排版 | 板块大标题加粗并带目录大纲，公司/项目抬头、`【短标题】` 与核心 AI 关键词全部加粗；禁用 `→` 箭头，清除多余空行 |

---

## 快速开始

### 1. 安装

```bash
# Claude Code
git clone https://github.com/TrueChenchu/aipm-resume-rewrite.git ~/.claude/skills/aipm-resume-rewrite

# 通用 Agent Skills 目录
git clone https://github.com/TrueChenchu/aipm-resume-rewrite.git ~/.agents/skills/aipm-resume-rewrite

# 或使用 skills CLI
npx skills add TrueChenchu/aipm-resume-rewrite
```

### 2. 触发

在对话里说：

```
用 aipm-resume-rewrite 改写这份简历：[附上简历 PDF/Word/MD]
```

```
把这份简历改写成 AI 产品经理版本，目标岗位 JD 如下：[粘贴 JD]
```

---

## 注意事项

- 本仓库只包含改写规则，不包含任何真实学员的简历或隐私信息。
- 改写结果中的 `[待按真实体感补充]` 占位符，务必由候选人按真实情况核对补齐后再投递。
- 产出简历文末的 3 条使用与面试兜底提醒仅供准备面试参考，**发简历前请删除**。

---

## License

[MIT](./LICENSE)
