# Anti-Homogeneous PPT

## Designed for

- Designed first for Muse. The metadata lives in `skill.yaml` beside this file, with no frontmatter in this file.
- Designed second for ChatGPT. ChatGPT Skills use the same Agent Skills format and the same `SKILL.md` playbook. In ChatGPT, start a new chat with "Build me a skill", upload this `SKILL.md`, review the draft, select Install, then use it by @-mentioning it. ChatGPT discovers a skill from the name and description in `SKILL.md` frontmatter, so when you install it through the API or as a zip bundle, add this frontmatter at the top of your copy: name `anti-homogeneous-ppt` and description "Make presentation slides that do not look AI generated or templated. Use it when designing a deck, writing a prompt for an AI slide tool, or reviewing slides that feel homogeneous."
- Designed third for other agents. Any agent that supports the Agent Skills format can read this `SKILL.md` directly. When it does not, paste the prompt in `examples/prompt.md` instead.

## When to use this skill

- Use this skill when the user asks for slides, a deck, a PPT, or a prompt that makes slides.
- Use it when the user says the slides look AI generated, templated, homogeneous, or like every other deck.
- Use it when the user asks to review, fix, or redesign slides that feel generic.
- Use it for any slide tool. PowerPoint, Keynote, Google Slides, Gamma, Canva, and AI slide generators all share the same failure modes.
- Do not force this style when the user gives an explicit visual direction that conflicts with it. The brief wins. Apply this skill to the axes the brief leaves free.

## The five rules

These five rules are the core of the skill. Apply all five together. One rule alone does not fix a homogeneous deck.

### Rule 1. Build hierarchy with space and type, not with cards

- Ban side accent color cards, rounded rectangle containers, repeated grid cards, and floating shadows.
- Prefer open layout. Use white space, alignment, font size, and thin rules to build information hierarchy.
- Ask for every container whether it carries meaning. Remove it when it only decorates.
- Let one element be large and one element be quiet on each page. Do not make every block the same weight.

### Rule 2. Ban AI slop visuals

- Ban the AI Slop design style. Avoid meaningless gradients, glow effects, glassmorphism, decorative geometric shapes, capsule tags, and floods of linear icons.
- Give every visual element a clear information job. Remove it when it only fills space.
- Treat an icon as a claim. Use it only when it helps the reader understand faster than text alone.
- Prefer a real number, a real quote, a real image, or a real diagram over a decorative shape.

### Rule 3. Design like an editorial page

- Use Editorial Design logic. Refer to international design magazines and high end brand proposals as the reference point.
- Use asymmetric composition, one unified baseline grid, strong size contrast with tension, and deliberate negative space.
- Avoid mechanical centering and even distribution. Centered and evenly spaced is the default that makes decks look alike.
- Align to a grid but break it on purpose for the focal point. A page with no focal point has no reading order.

### Rule 4. Keep one restrained visual system for the whole deck

- Use one unified and restrained visual system for the whole deck.
- Use in principle only one main color, one accent color, and neutrals. Use no more than two font families.
- Never add a color, a weight, or a decorative style only to tell modules apart. Distinguish modules with position, size, and spacing instead.
- Define the system once at the start. Write down the exact colors, the two fonts, and their roles. Reuse them on every page without improvising new ones.

### Rule 5. Design each page for its own narrative job

- Design each page independently from its narrative purpose and its information structure.
- Build a clear visual focus and a clear reading path on each page.
- Ban repeated use of the template structure of top title plus subtitle plus three column cards plus bottom summary.
- Keep visual rhythm and design coherence across the deck by reusing the same system from Rule 4, not by reusing the same layout. Same system with different layouts reads as coherent. Same layout with different text reads as templated.

## Workflow

### Understand the story before you design

- Ask what each page must make the reader think or do. Write that as one sentence per page.
- Sort pages by job. A claim page, a comparison page, an evidence page, and a closing page need different layouts.
- Cut content that has no job on its page. A page with less content is easier to design well.

### Define the restrained system first

- Pick one main color, one accent color, and two or three neutrals. Name each color and its job.
- Pick one font family for display and one for body, or one family with clear weight and size roles. Name each role.
- Set a type scale with at most four sizes. Set a baseline grid and a margin rule. Write these down before you draw any page.
- Test the system on the hardest page first. A system that only works on a simple title page is not a system.

### Design one page at a time

- Start from the focal point. Decide what the eye should land on first and make it the largest or the most contrasted element.
- Draw the reading path next. The eye should move from the focal point to the supporting evidence in one clear order.
- Use negative space as a design element. Leave at least one generous empty area on each page.
- Use a thin rule, a size change, or a position change to separate ideas. Do not reach for a card, a background block, or a shadow first.

### Review against the five rules

- Check each page against Rule 1 to Rule 5 in order. Fix the first violation before you polish anything else.
- Check the deck as a whole. Flip through it fast. Two pages in a row with the same layout is a warning sign.
- Check the AI tells. If a stranger could guess the deck came from a template or an AI tool in three seconds, find the tell and remove it.
- Ask whether the design could belong to a different topic with only the text changed. When the answer is yes, the layout is still generic. Change the layout, not the text.

## Copy paste prompt

Use this block when the user wants a prompt to paste into an AI slide tool. Keep the wording close to the original. Add the topic, the audience, and the page count after it.

English version:

```
Design this deck with an anti-homogeneous, editorial style. Avoid anything that looks AI generated or templated.

1. Do not use side accent color cards, rounded rectangle containers, repeated grid cards, or floating shadows. Build hierarchy with white space, alignment, font size, and thin rules.
2. Do not use AI Slop style. Avoid meaningless gradients, glow effects, glassmorphism, decorative geometric shapes, capsule tags, and floods of linear icons. Every visual element must have a clear information function.
3. Use Editorial Design logic. Refer to international design magazines and high end brand proposals. Use asymmetric composition, a unified baseline grid, strong size contrast, and deliberate negative space. Avoid mechanical centering and even distribution.
4. Use one unified and restrained visual system for the whole deck. Use only one main color, one accent color, and neutrals. Use no more than two font families. Do not add colors, weights, or decoration only to tell modules apart.
5. Design each page independently from its narrative purpose and information structure. Build a clear visual focus and reading path. Do not repeat the template of top title plus subtitle plus three column cards plus bottom summary. Keep visual rhythm and coherence across the deck.
```

Chinese version, close to the source:

```
请用去同质化、编辑式设计的风格做这套 PPT，避免一看就是 AI 生成或模板化的感觉。

01 | 禁止使用侧边强调色卡片、圆角矩形容容器、重复网格卡片及悬浮阴影；优先采用开放式排版，通过留白、对齐、字号和细分割线建立信息层级。
02 | 禁止 AI Slop 设计风格，避免无意义的渐变色、发光效果、玻璃拟态、装饰性几何图形、胶囊标签及泛滥的线性图标；所有视觉元素必须具有明确的信息表达功能。
03 | 采用 Editorial Design（编辑式设计）的排版逻辑，参考国际设计杂志及高端品牌提案，运用非对称构图、统一基线网格、具有张力的字号对比和有意识的负空间，避免机械式居中与平均分布。
04 | 全套 PPT 使用统一且克制的视觉系统，原则上仅使用一种主色、一种强调色及中性色，字体家族不超过两种；禁止为了区分信息模块而随意增加颜色、字重和装饰样式。
05 | 根据每页内容的叙事目的和信息结构独立设计版式，建立清晰的视觉焦点与阅读动线；禁止反复套用「顶部标题 + 副标题 + 三栏卡片 + 底部总结」的模板化结构，保持整套幻灯片的视觉节奏与设计连贯性。
```

## Self check checklist

- No side accent color cards on any page.
- No rounded rectangle containers used as decoration.
- No repeated grid of identical cards.
- No floating shadows.
- No meaningless gradient, glow, or glass effect.
- No decorative geometric shapes.
- No capsule tags.
- No flood of linear icons.
- Every visual element can explain its information job in one sentence.
- At least one page uses asymmetric composition.
- No two consecutive pages share the same layout.
- Whole deck uses one main color, one accent color, and neutrals only.
- Whole deck uses no more than two font families.
- Each page has one clear focal point.
- Each page has one clear reading path.

## Common failures

- The deck follows all five rules on the title page and drops them on content pages. Apply the rules to content pages first.
- The accent color becomes a second main color. Keep the accent rare. Use it for one focal element per page at most.
- Negative space gets filled because the page looks empty. Empty space is the design. Fill it only with content that earns its place.
- The layout varies but the system changes too. Vary the layout and keep the system fixed. That is how coherence works.
- The user asks for three column cards because the content has three points. Three points do not require three cards. Try a large number with a short line, a timeline, a comparison with a rule, or a single statement with evidence below it.

## Source

- The five rules in this skill come from a widely shared Chinese post titled with five prompts to reduce AI flavor in PPT. The Chinese version in the prompt section above preserves the source wording. The English version is a faithful translation for use in English tools.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.
