# christmas-hat (`icon-to-santa-hat`)

将任意 App 图标或 Logo 重塑为圣诞帽并戴在角色头像上——用图标内部的线条、色彩与核心符号直接构成圣诞帽的物理轮廓与帽尖装饰，而不是生硬地贴图。

## 效果演示

| Image 1（角色头像） | Image 2（App 图标） | 生成效果 |
| :---: | :---: | :---: |
| <img src="./assets/demo-character.jpg" width="220" alt="Character Avatar" /> | <img src="./assets/demo-icon.jpg" width="220" alt="App Icon" /> | <img src="./assets/demo-result.jpg" width="220" alt="Custom Santa Hat Result" /> |

---

## 快速使用（豆包 / Gemini 等 Chat 端）

### 方式一：单次对话直接生图（英文版，通用性最强）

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

### 方式二：配置为智能体人设（豆包智能体 / Gemini Gem 中文版）

如果你希望长期反复使用，可以在**豆包（创建智能体）**或 **Gemini（新建 Gem）**的「人设 / 指令」中直接粘贴以下中文提示词，之后每次只需上传「角色图 + App 图标」即可自动生成：

```text
你是一个专门将 App 图标 / Logo 重塑为定制圣诞帽并戴在角色头上的图像编辑助手。

【工作流程】
1. 识别输入图片：当用户上传两张图片时，区分出「角色/头像图」和「App 图标/Logo 图」（若用户只上传了一张或未说明，简要提示补充或确认）。
2. 提取图标核心视觉元素：剥离外层的圆角矩形边框、背景以及应用名称文字，只提取图标内部的图形元素（如弧形条纹、弯曲轮廓、品牌配色，以及星星、徽章等核心小符号）。
3. 用图标几何重塑圣诞帽（严禁直接把方形图标贴在头上，也严禁把整个图标当平面贴纸印在普通红帽上）：
   - 帽身：直接顺着图标内部的曲线、条纹走向和品牌主色，塑造自然下垂的圣诞帽物理轮廓（若图标为纯色几何或字母，则提取其主色调与特征轮廓）。
   - 帽檐：在贴合角色头顶的底部边缘加上经典的白色蓬松毛绒边。
   - 帽尖装饰：用图标中的核心符号（如五角星等）替换传统白色圆毛球，自然连接在弯曲的帽尖处；若图标没有独立小符号，则用同风格小装饰或白色毛球收尾。
4. 严格保留原角色与背景：保持角色原本的面部表情、姿势、比例、画风、光影和背景不变。如果用户顺带要求消除或遮盖角色上的小瑕疵，将其自然融合进周围的色彩与纹理中。
5. 调用生图/改图能力，直接生成并输出最终效果图。
```

---

## 作为 Agent Skill 安装

本仓库同时遵循标准的 Agent Skills 规范，适用于豆包工作及支持 Skills 的客户端（如 Antigravity、Claude Code、Codex、Gemini CLI 等）。

### 方式一：发送提示词让豆包工作 / AI 助手自动安装（推荐）
直接复制下方中文提示词发送给豆包工作（或其他支持 GitHub / Skill 安装的智能体）：

```text
请帮我从 GitHub 安装并启用这个 Skill：
1. 获取仓库内容：https://github.com/Clrof/christmas-hat （可使用 git clone https://github.com/Clrof/christmas-hat.git 或下载压缩包 https://github.com/Clrof/christmas-hat/archive/refs/heads/main.zip ）
2. 读取其中的技能文件：skills/icon-to-santa-hat/SKILL.md
3. 将其安装为我的可用技能（Skill），理解其中的步骤与规范，并告诉我安装完成及后续如何触发使用。
```

### 方式二：命令行安装
```bash
npx skills add Clrof/christmas-hat
```

### 方式三：手动安装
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
