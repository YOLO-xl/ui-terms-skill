# UI 修饰词完整词库（79 组）

涵盖页面布局、材质光影、色彩明暗、排版密度、组件状态、动效、响应式与无障碍、技术栈词及防「AI 味」约束。

---

## 1. 页面布局（15 组）

> 一次选一种主布局。

| 英文修饰词 | 意思 | 用在哪 |
| --- | --- | --- |
| `Bento grid layout, modular asymmetric cards, uniform gutter spacing, rounded tiles` | 便当盒网格 | 产品功能展示、个人主页、概览面板。 |
| `Collapsible left sidebar, sticky top header, scrollable main workspace` | 侧栏 + 顶栏 + 主工作区 | SaaS 后台、AI 对话工具、文档应用。 |
| `Three-column layout, navigation rail + item list + detail pane` | 三栏主从 | 邮件客户端、工单系统、笔记和 IM。 |
| `50/50 split-screen layout, fixed left visual panel, scrollable right content` | 左右分屏 | 登录注册页、产品引导页。 |
| `Masonry grid layout, variable height cards` | 瀑布流 | 灵感库、图库、商品流。 |
| `Floating bottom dock, detached pill navigation bar, floating toolbar` | 悬浮底栏 / 悬浮工具栏 | 移动端 App、画布类工具。 |
| `Kanban board layout, horizontal scrollable columns, draggable task cards` | 看板 | 项目管理、需求流转、销售漏斗。 |
| `Centered single-column layout, max-width 680px reading container` | 居中单栏 | 博客文章、设置页、长表单、结算流程。 |
| `Dashboard grid, top KPI stat row, 2/3 primary chart + 1/3 breakdown panel, bottom data table` | 多卡片仪表盘 | 经营分析看板、设备监控。 |
| `Landing page: hero section with headline and CTA, feature grid, social proof, pricing, FAQ, footer` | 落地页的标准分区 | 产品官网。把要哪几个区块按顺序写出来。 |
| `Three-tier pricing table, highlighted recommended plan` | 三档价格表 | 定价页。 |
| `Docs layout: left nav tree, centered content, right on-this-page TOC` | 文档站三栏 | 技术文档、帮助中心。 |
| `Mobile bottom tab bar, bottom sheet, safe-area padding` | 底部标签栏 + 底部弹层 | 手机 App。 |
| `Side drawer / slide-over panel` | 侧边抽屉 | 在列表页上查看或编辑详情，不离开当前页。 |
| `Mobile-first responsive, breakpoints sm/md/lg, stack on mobile` | 移动优先的响应式 | 任何要在手机上看的页面。不写这句，生成的页面在手机上常常错位。 |

---

## 2. 材质、边框和光影（11 组）

> 选一种主要的分层方式：细边框或阴影，不要两种都写重。

| 英文修饰词 | 意思 | 用在哪 |
| --- | --- | --- |
| `1px hairline borders, subtle dividers, no heavy drop shadows` | 极细边框 | 用细线代替厚重阴影。 |
| `border-white/10` | Tailwind 的半透明边框类名 | 只对生成 Tailwind 代码的工具有效。图像生成工具不认识它。 |
| `Soft diffused elevation, multi-layered ambient shadows` | 柔和弥散阴影 | 卡片轻轻浮起。 |
| `Subtle top inner highlight, 1px top edge highlight` | 顶部内高光 | 暗色模式下让卡片和按钮更有质感。 |
| `Subtle radial glow, spotlight gradient behind hero element` | 径向微光 | 暗色官网首屏，突出产品图。 |
| `Soft mesh gradient background, aurora blur` | 弥散渐变背景 | 毛玻璃或空白首屏的底色。 |
| `Subtle film grain texture, paper noise overlay` | 噪点纹理 | 减少纯色块的塑料感。 |
| `Hard offset shadow (4px 4px 0px #000), zero blur` | 硬偏移阴影 | 新粗野主义的核心特征。 |
| `Dot grid background / subtle grid pattern` | 点阵或网格底纹 | 开发者工具官网、画布类产品。 |
| `Gradient border, 1px glowing gradient stroke` | 渐变描边 | 暗色界面里突出一张卡片或一个输入框。 |
| `Consistent border radius scale (e.g. 8px controls, 12px cards)` | 统一的圆角规格 | 防止每个元素圆角都不一样。 |

---

## 3. 色彩和明暗（9 组）

> 色值对生成代码的工具有效。图像生成工具通常不会严格按色值出图。

| 英文修饰词 | 意思 | 用在哪 |
| --- | --- | --- |
| `Warm off-white background (#FAF9F6), charcoal text (#1A1A1A)` | 暖白底 + 炭黑字 | 阅读和内容类产品，比纯白耐看。 |
| `Deep slate dark mode (#0F172A), layered dark surfaces (#1E293B)` | 深石板灰暗色 | 长时间使用的后台和开发工具。 |
| `True black background (#000000), high-contrast white text, zinc borders` | 纯黑暗色 | 锐利的极客风格。 |
| `Monochrome neutral palette with a single accent color` | 黑白灰 + 一个强调色 | 最不容易出错的配色。 |
| `Muted pastel palette, desaturated earthy tones` | 低饱和柔和色 | 健康、冥想、母婴、生活方式类。中文常说的「莫兰迪色」在英文里没有对应的固定说法，写 muted 或 desaturated。 |
| `Semantic status colors (green success, amber warning, red error), WCAG AA contrast` | 语义色 + 对比度达标 | B 端表格、告警系统、金融数据。 |
| `Support both light and dark themes via CSS variables / design tokens` | 用变量支持明暗两套主题 | 需要切换主题的产品。一开始就写，后面加很麻烦。 |
| `60-30-10 color rule` | 主色 60%、辅色 30%、强调色 10% | 控制颜色的比例。 |
| `Respect prefers-color-scheme` | 跟随系统的明暗设置 | 网页和桌面应用。 |

---

## 4. 排版和信息密度（8 组）

> 留白和紧凑是相反的要求，只选一个。

| 英文修饰词 | 意思 | 用在哪 |
| --- | --- | --- |
| `Tabular numbers (tabular-nums), right-aligned metrics` | 等宽数字、右对齐 | 表格和指标卡里的数字不会跳动错位。 |
| `Monospace technical labels, uppercase tracked micro-headers, Inter + JetBrains Mono` | 等宽标签 + 大写小标题 | 开发者工具和硬件面板。 |
| `Editorial serif headings with clean sans-serif body, tight display tracking` | 衬线标题 + 无衬线正文 | 官网、博客、品牌页。 |
| `Generous whitespace, airy padding, 8px spacing grid` | 大留白、8px 间距网格 | 防止元素挤成一团。 |
| `Compact density, tight line-height, condensed table rows` | 紧凑排版 | 专业工具、后台、复杂表单。 |
| `Clear type scale (e.g. 12/14/16/20/24/32), consistent hierarchy` | 固定的字号阶梯 | 防止字号随意出现。 |
| `Max line length 65ch, text-wrap: balance for headings` | 限制行宽、标题均衡换行 | 长文阅读页。 |
| `System font stack / PingFang SC for Chinese` | 系统字体，中文指定苹方等字体 | 中文界面。不写时，中文可能落到不合适的默认字体。 |

---

## 5. 组件和状态（13 组）

> 把要的组件直接点名。状态也要点名，否则通常只生成正常状态。

| 英文修饰词 | 意思 | 用在哪 |
| --- | --- | --- |
| `Command palette (⌘K)` | 命令面板 | 键盘优先的工具。 |
| `Breadcrumb trail / Segmented control / Pill-shaped tabs` | 面包屑 / 分段控件 / 胶囊标签页 | 导航和视图切换。 |
| `Floating action button (FAB)` | 悬浮操作按钮 | Material 风格的手机 App。苹果风格的界面一般不用。 |
| `Sparkline mini-charts / Status badge with pulsing dot` | 迷你趋势线 / 带脉冲点的状态标签 | 指标卡、设备状态。 |
| `Skeleton loading state / Empty state with clear CTA / Toast notification` | 骨架屏 / 空态 / 轻提示 | 加载、无数据、操作反馈。 |
| `Ghost secondary button / Toggle switch / Filter chips / Stepper` | 幽灵按钮 / 开关 / 筛选标签 / 步骤条 | 表单和筛选。 |
| `Inline editable fields / Sticky table header` | 行内编辑 / 表头吸顶 | 数据表格。 |
| `Hover lift / Focus ring / Smooth micro-transitions` | 悬停浮起 / 焦点环 / 细微过渡 | 交互细节。 |
| `Modal dialog / Popover / Tooltip / Dropdown menu / Context menu` | 对话框 / 气泡卡片 / 提示 / 下拉菜单 / 右键菜单 | 各种浮层。点名用哪一种，避免全做成对话框。 |
| `Accordion / Combobox with search / Date picker` | 折叠面板 / 可搜索下拉 / 日期选择 | 表单和设置页。 |
| `Data table with sorting, filtering, pagination, row selection` | 可排序、筛选、分页、多选的表格 | 后台列表页。四项功能要逐个写出来。 |
| `Avatar group / Progress bar / Tag / Carousel` | 头像组 / 进度条 / 标签 / 轮播 | 常见展示组件。 |
| `Hover, active, focus, disabled, loading, error states for every control` | 每个控件的六种状态 | 任何要真正上线的界面。 |

---

## 6. 动效（6 组）

> 动效词在生成代码时很常用。时长和缓动方式要写具体。

| 英文修饰词 | 意思 | 用在哪 |
| --- | --- | --- |
| `Ease-out transitions, 150–200ms duration` | 缓出过渡，150 到 200 毫秒 | 按钮、悬停、展开这类小动效的常用时长。 |
| `Spring animation` | 弹簧动画 | 有物理感的移动和缩放。 |
| `Staggered entrance animation` | 依次入场 | 列表和卡片一个接一个出现。 |
| `Scroll-triggered reveal / Parallax` | 滚动触发显示 / 视差 | 官网和落地页。 |
| `Micro-interactions` | 微交互 | 点赞、开关、复制成功这类小反馈。 |
| `Respect prefers-reduced-motion` | 尊重「减少动态效果」设置 | 无障碍要求，做动效时一起写。 |

---

## 7. 响应式和无障碍（4 组）

> 这几条不写，工具常常不做。

| 英文修饰词 | 意思 | 用在哪 |
| --- | --- | --- |
| `Touch targets at least 44px` | 点击区域至少 44px | 手机界面。 |
| `Full keyboard navigation, visible focus states` | 全键盘可操作，焦点可见 | 桌面工具和后台。 |
| `Semantic HTML, ARIA labels for icon buttons` | 语义化标签，图标按钮加说明 | 读屏软件能读出界面。 |
| `No horizontal scroll at 375px width` | 375px 宽度下不横向滚动 | 检查手机适配的一句话。 |

---

## 8. 技术栈词（6 组，只对生成代码的工具有效）

> 在 v0、Claude、Cursor 里，这些词直接决定代码怎么写。

| 英文修饰词 | 意思 | 用在哪 |
| --- | --- | --- |
| `Tailwind CSS` | 原子化 CSS 框架 | 多数 AI 工具生成界面时的默认选择。 |
| `shadcn/ui + Radix UI` | 组件库和它底层的无样式组件 | 要可访问、可改样式的组件时。 |
| `lucide-react icons, 1.5px stroke` | 线性图标库 | 统一图标风格，防止混用几套图标。 |
| `Framer Motion / Motion` | React 动画库 | 要入场、布局、手势动画时。 |
| `Recharts / Chart.js` | 图表库 | 仪表盘里的图表。 |
| `Single-file HTML, no build step, no external dependencies` | 单文件 HTML，不要构建 | 要一个能直接打开的原型时。 |

---

## 9. 防「AI 味」的约束（7 组）

> 在生成代码的工具里直接写 `avoid` 有效。图像生成工具对否定句不敏感，要写进专门的 `negative prompt` 栏，或改成正面描述。

| 英文修饰词 | 意思 | 用在哪 |
| --- | --- | --- |
| `Avoid generic purple-blue AI gradients, avoid oversaturated neon glows` | 不要紫蓝渐变和过饱和霓虹光 | 最常见的 AI 默认配色。 |
| `No heavy drop shadows, no decorative blobs, no unnecessary icons` | 不要重阴影、装饰色块和多余图标 | 去掉过度装饰。 |
| `Use realistic domain-specific copy and metrics, no Lorem Ipsum` | 用贴近业务的真实文案和数字 | 假文案会让界面看着像模板。 |
| `Maximum 2 font families and 1 accent color, strict alignment` | 最多 2 种字体、1 个强调色 | 保持克制。 |
| `No emoji as icons, no centered-everything layout` | 不用 emoji 当图标，不要全部居中 | 另外两个常见的 AI 默认做法。 |
| `No gradient text, no glassmorphism unless asked` | 不要渐变文字，没要求就不用毛玻璃 | 去掉工具爱加的效果。 |
| `Don't wrap everything in cards` | 不要把所有内容都装进卡片 | 防止卡片套卡片。 |
