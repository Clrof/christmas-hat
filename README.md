# icon-to-santa-hat

一个用于**多模态生图/改图模型**（如豆包、Gemini 等）及 Agent 框架的标准化 Skill：将任意 App 图标或 Logo 转化为角色头像上的定制圣诞帽，保留角色与背景一致，并用图标内部的线条、色彩和核心符号直接构成圣诞帽的物理轮廓与帽尖装饰。

## 目录结构

```text
icon-to-santa-hat/
├── README.md
└── skills/
    └── icon-to-santa-hat/
        └── SKILL.md
```

## 适用场景

- 用户上传一张**角色/头像图**和一张 **App 图标/Logo 图**，希望把图标变成角色头上的圣诞帽。
- 希望帽子呈现“由图标内部曲线/条纹构成帽身、核心符号替代绒球”的融合效果，而不是生硬地把方形图标贴在头上。

## 使用方式

### 1. 在生图对话模型中使用（豆包 / Gemini 等）
将 [`skills/icon-to-santa-hat/SKILL.md`](./skills/icon-to-santa-hat/SKILL.md) 的正文作为系统提示词或对话前置指令，然后上传「角色图」与「图标图」并发送需求即可。

### 2. 在支持 Agent Skills 的客户端中安装
将 `skills/icon-to-santa-hat` 目录复制到你的全局或项目技能目录中（例如 `.agents/skills/`），或推送到 GitHub 后通过技能管理工具安装。
