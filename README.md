# ui-terms Agent Skill

将 OpenFabrica 整理的 [《AI 生成界面常用修饰词手册》](https://openfabrica.github.io/pstack-guide/ui-terms/) 封装为可复用的 Agent Skill（采用渐进式披露结构，主文件精简，完整 99 组修饰词放在 `references/` 按需加载）。

## 目录结构

```text
ui-terms/
├── SKILL.md                        # 主入口：5 要素组合公式、工具差异、7 条防 AI 味约束、5 套组合示例
├── README.md                       # 安装与使用说明
└── references/
    ├── visual-styles.md            # 20 种视觉风格修饰词及适用场景
    └── modifiers-catalog.md        # 其余 9 大类共 79 组修饰词（布局/材质/色彩/排版/组件/动效/无障碍/技术栈/防 AI 味）
```

## 安装使用

### Antigravity（全局）
将本目录放入 `~/.gemini/config/skills/ui-terms/` 即可自动发现。

### 项目级（Antigravity / 通用 `.agents` 目录）
将本目录放入项目根目录的 `.agents/skills/ui-terms/` 下即可随仓库共享。

## 来源与署名

内容整理自 Mike（OpenFabrica / `@daveylan2`）发布的公开手册：[https://openfabrica.github.io/pstack-guide/ui-terms/](https://openfabrica.github.io/pstack-guide/ui-terms/)。  
手册中提及的 Linear、Stripe、Vercel、Notion、Apple、Teenage Engineering 等品牌名称仅用于指代其公开的设计风格。
