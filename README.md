# 活人感写作（human-writing）

一套面向专业写作的协作式写作技能（Skill），目标不是一次生成一篇长文，而是把问题研究清楚、把作者判断沉淀下来，再分章节交付一篇有材料、有观点、有现场感的文章。

核心是一套「Battle 式共同决策」流程：AI 不把用户的一句话直接扩写成观点、大纲或正文，而是在选题 → 核心观点 → 文章定位 → 大纲 → 章节 → 正文 → 全文审查 → 配图 的每一层都和作者来回确认，逐层推进。

## 适用场景

- **AIPM（AI 产品经理）文章**：公众号、行业分析、产品方法论、案例拆解、个人专业判断。
- **现实题材**：真人、历史、新闻、产品、行业、数据、教程、评测、商业稿，强调事实核验与来源归属。
- **虚构写作**：小说、故事，让人物通过选择与动作自己把事做出来。
- **多种文体**：知乎回答、论坛长帖、博客长文、观点评论、个人叙事、教程、口播稿等。
- **改稿**：先修论证和材料，再清句子，最后核现实/设定。

## 目录结构

```
human-writing/
├── SKILL.md                    # 技能主流程：AIPM 写作六阶段 + Battle 决策闸门
├── agents/
│   └── openai.yaml             # 供支持 Skill 的客户端（如 OpenAI 兼容端）调用
├── references/
│   ├── forum-prose.md          # 「像一个人在网上认真说话」的核心文风规则
│   ├── reality.md              # 现实题材的事实核验
│   ├── fiction.md              # 虚构写作方法论
│   ├── formats.md              # 不同文体的写法
│   ├── revision.md             # 改稿顺序与检查清单
│   └── aipm_style_samples.md   # 两篇参考样本的风格与结构分析
├── scripts/
│   └── check_prose.py          # 文风自检脚本
├── dist/
│   └── human-writing-lite.md   # 蒸馏版提示词（不能装 Skill 时直接粘贴使用）
├── LICENSE                     # MIT
└── VERSION
```

## 安装与使用

1. 把本目录作为 Skill 安装到你的客户端（支持 Skill 协议的 AI 客户端，例如 DeepSeek Harness）。
2. 在对话中调用 `human-writing`，按 SKILL.md 的流程与 AI 协作写作。

**没有 Skill 能力的聊天窗口**（ChatGPT、豆包、千问、DeepSeek 网页版等）：打开 `dist/human-writing-lite.md`，把分割线下面那段提示词整段贴到你的写作需求后面即可，它浓缩了完整版里最管用的五条规则。

## 文风自检

`scripts/check_prose.py` 用于改稿阶段的自查，可检测翻案腔、排比堆砌、抽象名词搭配具体动词、破折号滥用等问题。用法见 `references/revision.md` 的「使用检查脚本」一节。

## License

[MIT](./LICENSE)
