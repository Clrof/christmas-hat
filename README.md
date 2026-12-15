# christmas-hat (`icon-to-santa-hat`)

将任意 App 图标或 Logo 重塑为圣诞帽并戴在角色头像上——用图标内部的线条、色彩与核心符号直接构成圣诞帽的物理轮廓与帽尖装饰，而不是生硬地贴图。

## 效果演示

| Image 1（角色头像） | Image 2（App 图标） | 生成效果 |
| :---: | :---: | :---: |
| <img src="./assets/demo-character.jpg" width="220" alt="Character Avatar" /> | <img src="./assets/demo-icon.jpg" width="220" alt="App Icon" /> | <img src="./assets/demo-result.jpg" width="220" alt="Custom Santa Hat Result" /> |

---

## 快速使用（豆包 / Gemini 等 Chat 端）

1. 在对话框中按顺序上传两张图片：
   - **第一张图（Image 1）**：角色 / 头像图
   - **第二张图（Image 2）**：App 图标 / Logo 图
2. 复制下方英文 Prompt 直接发送即可（如需顺便去掉角色上的某个小瑕疵，在消息末尾补充一句说明即可）：

```text
Edit Image 1 (the character/avatar) by putting a custom Santa hat on the character's head, designed directly from Image 2 (the app icon/logo):

1. Extract internal motifs only: Take the internal graphic elements (such as curved stripes, sweeping arcs, geometric contours, brand colors, and any focal symbol like a star or emblem) from Image 2. Discard the outer rounded-square app frame and any text labels.
2. Build the Santa hat structure from those motifs (do NOT paste a square icon or print it flat onto a generic red hat):
   - Hat body: Shape the drooping silhouette of the Santa hat directly along the sweeping curves, stripes, or primary contours and brand colors of Image 2.
   - Brim: Add a classic white fluffy trim along the bottom edge resting naturally on the character's head.
   - Tip ornament: Replace the traditional round white pom-pom with Image 2's focal symbol (or a matching miniature accent if none exists), connected naturally to the curved hat tip.
3. Preserve Image 1: Keep the character's pose, expression, proportions, lighting, and background identical to Image 1. If any small cleanup or detail removal is requested, blend that area seamlessly with the surrounding color and texture.
```

---

## 作为 Agent Skill 安装

本仓库同时遵循标准的 Agent Skills 规范，适用于支持 Skills 的客户端（如 Antigravity、Claude Code、Codex、Gemini CLI 等）。

### 命令行安装
```bash
npx skills add Clrof/christmas-hat
```

### 手动安装
将仓库中的 [`skills/icon-to-santa-hat`](./skills/icon-to-santa-hat) 目录复制到你的全局或项目技能目录中（如 `~/.agents/skills/icon-to-santa-hat/` 或 `.agents/skills/icon-to-santa-hat/`）。

### 目录结构
```text
christmas-hat/
├── README.md
├── assets/
│   ├── demo-character.jpg
│   ├── demo-icon.jpg
│   └── demo-result.jpg
└── skills/
    └── icon-to-santa-hat/
        └── SKILL.md
```
