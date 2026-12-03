# anti-homogeneous-ppt

> 做一套一看就不像 AI 生成、不像模板的 PPT。
> Make presentation slides that do not look AI generated or templated.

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

**1. 当 Muse Skill 用**

把这个文件夹放到 `~/workspace/custom-skills/anti-homogeneous-ppt/`，在 Muse 里就能调用。完整方法是 [SKILL.md](./SKILL.md)。

**2. 当提示词用，贴给任何 AI 做 PPT 的工具**

复制 [examples/prompt.md](./examples/prompt.md)，贴在你的主题、受众和页数前面，中英文都有。

**3. 当检查清单用**

做完快速翻一遍全套：连续两页版式一样就是警报；陌生人 3 秒能看出是模板或 AI 做的，就找到那个破绽、删掉它。完整清单在 [SKILL.md](./SKILL.md)。

### 文件

- `SKILL.md` — 完整 Skill：5 条规则、工作流、提示词、自查清单、常见翻车点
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

**1. As a Muse skill**

Copy this folder to `~/workspace/custom-skills/anti-homogeneous-ppt/` and use it in Muse. The full method is in [SKILL.md](./SKILL.md).

**2. As a prompt for any AI slide tool**

Copy the prompt in [examples/prompt.md](./examples/prompt.md). Paste it before your topic, audience, and page count. It works in English and in Chinese.

English, short version:

```
Design this deck with an anti-homogeneous, editorial style. Avoid anything that looks AI generated or templated.

1. Do not use side accent color cards, rounded rectangle containers, repeated grid cards, or floating shadows. Build hierarchy with white space, alignment, font size, and thin rules.
2. Do not use AI Slop style. Avoid meaningless gradients, glow effects, glassmorphism, decorative geometric shapes, capsule tags, and floods of linear icons. Every visual element must have a clear information function.
3. Use Editorial Design logic. Refer to international design magazines and high end brand proposals. Use asymmetric composition, a unified baseline grid, strong size contrast, and deliberate negative space. Avoid mechanical centering and even distribution.
4. Use one unified and restrained visual system for the whole deck. Use only one main color, one accent color, and neutrals. Use no more than two font families. Do not add colors, weights, or decoration only to tell modules apart.
5. Design each page independently from its narrative purpose and information structure. Build a clear visual focus and reading path. Do not repeat the template of top title plus subtitle plus three column cards plus bottom summary. Keep visual rhythm and coherence across the deck.
```

**3. As a review checklist**

Use the checklist in [SKILL.md](./SKILL.md). Flip through the deck fast. Two pages in a row with the same layout is a warning sign. If a stranger can tell in three seconds that it came from a template, find the tell and remove it.

### Files

- `SKILL.md` — the full skill: the five rules, workflow, prompt, checklist, common failures
- `skill.yaml` — skill metadata for Muse
- `examples/prompt.md` — copy-paste prompt in English and Chinese
- `LICENSE` — MIT

### Source

The five rules come from a widely shared Chinese post titled with five prompts to reduce AI flavor in PPT. The Chinese wording in `examples/prompt.md` preserves the source. The English version is a faithful translation.

### License

MIT
