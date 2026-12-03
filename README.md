# anti-homogeneous-ppt

> 做一套一看就不像 AI 生成、不像模板的 PPT。
> Make presentation slides that do not look AI generated or templated.

> 首先为 Muse 和 ChatGPT 专门设计，其次才是其他 Agent。
> Designed first for Muse and ChatGPT, then for other agents.

[English version below](#english)

---

## 中文

### 这是什么

这是一个通用、可复用的 Skill，帮你做 PPT，也帮你写给 AI 做 PPT 的提示词。

它把网上流传很广的 5 条“减少 AI 味的 Prompt”整理成一套完整方法：不只是 5 句话，而是先定视觉系统、再逐页设计、最后逐页自查的工作流。任何主题、任何受众、任何做 PPT 的工具都可以用，PowerPoint、Keynote、Google Slides、Gamma、Canva AI 都适用。

### 5 条规则，一句话版

1. 用留白和字号建立层级，不用卡片。不用侧边强调色卡片、圆角矩形容容器、重复网格卡片和悬浮阴影。
2. 禁止 AI Slop 视觉。不用无意义的渐变色、发光效果、玻璃拟态、装饰性几何图形、胶囊标签和泛滥的线性图标，每个视觉元素都必须有明确的信息表达功能。
3. 按编辑式设计做排版。参考国际设计杂志和高端品牌提案，用非对称构图、统一基线网格、有张力的字号对比和有意识的负空间，不用机械式居中和平均分布。
4. 全套只用一套克制的视觉系统。原则上一种主色、一种强调色加中性色，字体不超过两种，不为区分模块而随意加颜色、字重和装饰。
5. 每页按自己的叙事目的单独设计。每页一个视觉焦点、一条阅读动线，不反复套用「顶部标题 + 副标题 + 三栏卡片 + 底部总结」的模板，用同一套系统、不同版式保持连贯。

### 怎么用

**1. 作为 Muse Skill（首选）**

这是为 Muse 优先设计的用法。元数据在 `skill.yaml` 里，方法全文在 [SKILL.md](./SKILL.md)，`SKILL.md` 本身不带 frontmatter。

把这个文件夹放到 `~/workspace/custom-skills/anti-homogeneous-ppt/`，在 Muse 里就能调用。让 Muse 做 PPT、改 PPT、审 PPT 时，它会按这 5 条规则先定系统、再逐页设计、最后逐页自查。

**2. 作为 ChatGPT Skill（其次）**

这也是为 ChatGPT 专门设计的用法。ChatGPT 的 Skill 同样用 Agent Skills 格式，核心就是同一个 `SKILL.md`。

在 ChatGPT 里新开一个对话，说“Build me a skill”，上传这个仓库的 `SKILL.md`，检查它生成的草稿，点 Install 安装到你的工作区，之后用 `@anti-homogeneous-ppt` 点名调用它，或者让 ChatGPT 在相关任务里自动选用。

走 API 或 zip 包安装时，ChatGPT 靠 `SKILL.md` 顶部的 frontmatter 识别 Skill，要在你的那份顶部加上：

```yaml
---
name: anti-homogeneous-ppt
description: Make presentation slides that do not look AI generated or templated. Use it when designing a deck, writing a prompt for an AI slide tool, or reviewing slides that feel homogeneous.
---
```

注意：仓库里的 `SKILL.md` 为了适配 Muse 没有加这段 frontmatter，内容本身和 ChatGPT 版完全一致，只差这段元数据。

**3. 作为其他 Agent 的 Skill**

其他支持 Agent Skills 格式的 Agent，可以直接读取这个 `SKILL.md`。

不支持 Skill 格式的 Agent，就把 [examples/prompt.md](./examples/prompt.md) 里的提示词贴给它，贴在你的主题、受众和页数前面，中英文都有。

**4. 当检查清单用**

做完快速翻一遍全套：连续两页版式一样就是警报；陌生人 3 秒能看出是模板或 AI 做的，就找到那个破绽、删掉它。完整清单在 [SKILL.md](./SKILL.md)。

### 文件

- `SKILL.md` — 完整 Skill：适用对象、5 条规则、工作流、提示词、自查清单、常见翻车点
- `skill.yaml` — Muse 的 Skill 元数据
- `examples/prompt.md` — 可直接复制粘贴的中英文提示词
- `LICENSE` — MIT

### 来源

5 条规则来自一篇广为流传的中文帖子，标题大意是“给大家 5 个非常好用、减少 AI 味的 Prompt”。`examples/prompt.md` 里的中文保留了原文，英文是忠实翻译。

### 协议

MIT

---

## English

### What this is

This is a generic, reusable skill for designing PPT decks and for prompting AI slide tools.

It turns five widely shared prompts for reducing AI flavor into a complete method: not just five lines, but a workflow that defines a visual system first, designs each page on its own, and checks each page at the end. It works for any topic, any audience, and any slide tool, including PowerPoint, Keynote, Google Slides, Gamma, and Canva AI.

### The five rules in one line each

1. Build hierarchy with space and type, not with cards. No side accent cards, rounded containers, repeated grid cards, or floating shadows.
2. Ban AI Slop visuals. No meaningless gradients, glow, glassmorphism, decorative shapes, capsule tags, or floods of linear icons. Every visual must carry information.
3. Design like an editorial page. Refer to international design magazines and high end brand proposals. Use asymmetric composition, one baseline grid, strong size contrast, and deliberate negative space. No mechanical centering or even distribution.
4. Keep one restrained system for the whole deck. One main color, one accent color, and neutrals. No more than two font families. Do not add colors, weights, or decoration only to tell modules apart.
5. Design each page for its own narrative job. One focal point and one reading path per page. Never repeat top title plus subtitle plus three-column cards plus bottom summary. Keep coherence with the same system and different layouts.

### How to use

**1. As a Muse skill (first)**

This is the primary design target. The metadata lives in `skill.yaml`, the full method lives in [SKILL.md](./SKILL.md), and `SKILL.md` itself carries no frontmatter.

Copy this folder to `~/workspace/custom-skills/anti-homogeneous-ppt/` and use it in Muse. When Muse designs, revises, or reviews slides, it defines the system first, designs each page on its own, and checks each page at the end, following the five rules.

**2. As a ChatGPT skill (second)**

This is also a first-class design target. ChatGPT Skills use the same Agent Skills format, and the core is the same `SKILL.md`.

In ChatGPT, start a new chat with "Build me a skill", upload this repository's `SKILL.md`, review the draft ChatGPT generates, select Install to add it to your workspace, then use it by @-mentioning `anti-homogeneous-ppt`, or let ChatGPT pick it automatically on relevant tasks.

When you install it through the API or as a zip bundle, ChatGPT discovers a skill from the name and description in `SKILL.md` frontmatter, so add this block at the top of your copy:

```yaml
---
name: anti-homogeneous-ppt
description: Make presentation slides that do not look AI generated or templated. Use it when designing a deck, writing a prompt for an AI slide tool, or reviewing slides that feel homogeneous.
---
```

Note: the `SKILL.md` in this repository has no frontmatter, so it fits Muse. The content is identical to the ChatGPT version. Only that metadata block differs.

**3. As a skill for other agents**

Any other agent that supports the Agent Skills format can read this `SKILL.md` directly.

For an agent that does not support skills, paste the prompt in [examples/prompt.md](./examples/prompt.md) before your topic, audience, and page count. It works in English and in Chinese.

English, short version:

```
Design this deck with an anti-homogeneous, editorial style. Avoid anything that looks AI generated or templated.

1. Do not use side accent color cards, rounded rectangle containers, repeated grid cards, or floating shadows. Build hierarchy with white space, alignment, font size, and thin rules.
2. Do not use AI Slop style. Avoid meaningless gradients, glow effects, glassmorphism, decorative geometric shapes, capsule tags, and floods of linear icons. Every visual element must have a clear information function.
3. Use Editorial Design logic. Refer to international design magazines and high end brand proposals. Use asymmetric composition, a unified baseline grid, strong size contrast, and deliberate negative space. Avoid mechanical centering and even distribution.
4. Use one unified and restrained visual system for the whole deck. Use only one main color, one accent color, and neutrals. Use no more than two font families. Do not add colors, weights, or decoration only to tell modules apart.
5. Design each page independently from its narrative purpose and information structure. Build a clear visual focus and reading path. Do not repeat the template of top title plus subtitle plus three column cards plus bottom summary. Keep visual rhythm and coherence across the deck.
```

**4. As a review checklist**

Use the checklist in [SKILL.md](./SKILL.md). Flip through the deck fast. Two pages in a row with the same layout is a warning sign. If a stranger can tell in three seconds that it came from a template, find the tell and remove it.

### Files

- `SKILL.md` — the full skill: designed-for targets, the five rules, workflow, prompt, checklist, common failures
- `skill.yaml` — skill metadata for Muse
- `examples/prompt.md` — copy-paste prompt in English and Chinese
- `LICENSE` — MIT

### Source

The five rules come from a widely shared Chinese post titled with five prompts to reduce AI flavor in PPT. The Chinese wording in `examples/prompt.md` preserves the source. The English version is a faithful translation.

### License

MIT
