---
name: ui-terms
description: >-
  UI prompt modifier handbook and anti-AI-slop design constraints (99 curated English UI terms across 20 visual styles, layouts, surfaces, colors, typography, components, motion, accessibility, tech stack, and anti-AI constraints). Use whenever the user asks to design or generate a UI/frontend page, write or refine UI prompts for v0/Claude/Cursor/Figma Make/Google Stitch or image generators, choose a visual aesthetic, or remove generic "AI look" ("AI 味") from an interface.
---

# UI Terms & Anti-AI-Slop Handbook (`ui-terms`)

将抽象的「好看一点」转化为精确的英文视觉风格、布局、材质、色彩、排版、组件、动效、无障碍与防「AI 味」约束词。适用于直接生成前端 UI 代码，或为 v0、Claude、Cursor、Figma Make、Google Stitch 及图像生成工具编写/优化界面提示词。

## 1. 组合公式（核心方法）

组装一条完整、稳定的 UI 规范或提示词时，遵循 **5 要素公式**：

> **1 个视觉风格 + 1 个页面布局 + 1 组材质与色彩 + 1 条排版与信息密度 + 1 条防「AI 味」约束**

必要时再按需叠加：组件与状态、动效、响应式/无障碍、技术栈词。

### 防冲突原则
- **视觉风格一次只选一个**，且「风格名 + 特征词」一起写（比只写风格名更稳定）。不要混用互相冲突的风格（例如毛玻璃拟态 vs 新粗野主义）。
- **主分层方式二选一**：极细边框（hairline borders）或柔和阴影（elevation），不要两种都写重。
- **信息密度二选一**：大留白（generous whitespace）与紧凑排版（compact density）互斥，只选一个。

## 2. 代码工具 vs 图像工具的使用差异

| 工具类型 | 代表工具 | 提示词写法要点 |
| --- | --- | --- |
| **代码生成工具** | v0、Claude、Cursor、Antigravity | 能读懂精确色值（`#FAF9F6`）、Tailwind 类名（`border-white/10`）、技术栈词（`shadcn/ui`、`lucide-react`），且直接写 `avoid` / `no` 否定句有效。 |
| **图像生成工具** | Midjourney、Nano Banana 等 | 通常不严格遵守色值、不认识代码类名、对否定句不敏感。只保留风格、材质、光影和氛围词；否定要求写进 `negative prompt` 栏，或改写为正面描述。 |

## 3. 默认必守：防「AI 味」的 7 条约束

生成界面代码或编写 UI 提示词时，默认应用以下约束（除非用户明确要求相反效果）：

| 英文修饰词 | 意思 | 作用 |
| --- | --- | --- |
| `Avoid generic purple-blue AI gradients, avoid oversaturated neon glows` | 不要紫蓝渐变和过饱和霓虹光 | 避开最常见的 AI 默认配色 |
| `No heavy drop shadows, no decorative blobs, no unnecessary icons` | 不要重阴影、装饰色块和多余图标 | 去掉过度装饰 |
| `Use realistic domain-specific copy and metrics, no Lorem Ipsum` | 用贴近业务的真实文案和数字 | 避免假文案带来的模板感 |
| `Maximum 2 font families and 1 accent color, strict alignment` | 最多 2 种字体、1 个强调色，严格对齐 | 保持视觉克制 |
| `No emoji as icons, no centered-everything layout` | 不用 emoji 当图标，不要全部居中 | 避开常见 AI 默认布局/图标习惯 |
| `No gradient text, no glassmorphism unless asked` | 不要渐变文字，没要求就不用毛玻璃 | 去掉工具爱加的冗余特效 |
| `Don't wrap everything in cards` | 不要把所有内容都装进卡片 | 防止卡片套卡片 |

## 4. 开箱即用的组合示例（Presets）

可直接整段复用，并在末尾补充具体业务内容：

1. **AI 开发者工具**
   `Linear-inspired dark mode SaaS, collapsible left sidebar with Command palette (⌘K), 1px hairline borders & subtle top inner highlight, monospace technical labels with tabular-nums, avoid generic purple-blue AI gradients.`
2. **C 端效率 App**
   `Apple HIG style, floating bottom dock & Bento grid cards, warm off-white background (#FAF9F6) with soft diffused elevation, generous whitespace & squircle corners, use realistic daily data with no Lorem Ipsum.`
3. **IoT 监控台**
   `High-density pro UI with Teenage Engineering accents, dashboard grid with top KPI row, deep slate dark mode (#0F172A) with semantic status colors, compact spacing & monospace numerals, no decorative blobs.`
4. **React 后台列表页（生成代码用）**
   `shadcn/ui style with Tailwind CSS and lucide-react icons, collapsible left sidebar, data table with sorting, filtering, pagination and row selection, monochrome neutral palette with a single accent color, light and dark themes via CSS variables, include loading, empty and error states, no emoji as icons.`
5. **产品落地页（生成代码用）**
   `Swiss editorial style, landing page with hero, feature Bento grid, three-tier pricing and FAQ, warm off-white background with one vermilion accent, serif headings with sans-serif body, mobile-first responsive, staggered entrance animation that respects prefers-reduced-motion, no gradient text.`

## 5. 完整 99 组修饰词参考手册（按需读取）

需要挑选具体风格或细节修饰词时，按需阅读 `references/` 下的完整词库：

- **20 种视觉风格**（含适用场景、核心特征与避坑要点）：[references/visual-styles.md](./references/visual-styles.md)
- **其余 9 大类共 79 组修饰词**（页面布局、材质边框光影、色彩明暗、排版密度、组件状态、动效、响应式与无障碍、技术栈词、防 AI 味约束）：[references/modifiers-catalog.md](./references/modifiers-catalog.md)

## 6. 执行步骤与自检

当使用本 Skill 协助用户写 UI 提示词或生成前端界面时：

1. **确认目标**：明确产品类型、目标工具（代码生成 vs 图像生成）和用户偏好的风格/调性。
2. **查阅词库**：按需读取 [visual-styles.md](./references/visual-styles.md) 和 [modifiers-catalog.md](./references/modifiers-catalog.md)，按「5 要素公式」挑选互不冲突的修饰词。
3. **落地输出**：
   - 若用户需要 **UI 提示词**：输出可直接复制的英文组合提示词（面向图像工具时自动拆分出 `negative prompt` 或改写为正面描述），并附简要中文说明。
   - 若用户需要 **直接写界面代码**：先在内部锁定 5 要素规格，再严格按所选风格、布局、色彩、排版、状态和无障碍要求实现。
4. **交付前自检**：
   - [ ] 仅选定 1 种主视觉风格，无冲突风格混搭；
   - [ ] 已避开紫蓝渐变、重阴影、装饰色块、emoji 图标、卡片套卡片、Lorem Ipsum 等「AI 味」通病；
   - [ ] 数据与指标使用了等宽数字（`tabular-nums`）与真实业务文案；
   - [ ] 交互控件包含必要状态（hover/focus/disabled/loading/empty/error）与基础无障碍（对比度、焦点环、`prefers-reduced-motion`、移动端无横向滚动）。

---

*内容整理自 OpenFabrica（Mike / `@daveylan2`）公开手册：[AI 生成界面常用修饰词手册](https://openfabrica.github.io/pstack-guide/ui-terms/)。文中涉及的 Linear、Stripe、Vercel、Notion、Apple、Teenage Engineering 等品牌仅用于指代其公开的设计风格。*
