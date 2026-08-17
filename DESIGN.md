# Omoikane Design System

> 本設計精神承襲自 AIBox-TH 專案（DESIGN.md），抽離通用原則並以 Omoikane 品牌故事（思兼神 — 智慧之神）客製化。

## Visual Theme & Atmosphere

**Mood**: 專業企業級平台，深色外殼提供沉浸式體驗，淺色內容區確保長時間閱讀舒適度。整體調性呼應「思兼神」——智慧、沉穩、光明重現。

**Density**: 中等密度，資訊豐富但不擁擠，適合 enterprise 應用場景。

**Design Philosophy**:
- 外殼固定深色，內容區支援亮/暗主題切換
- 雙層架構：Shell (固定) + Content (可切換)
- UI 框架：TBD（初始化階段，待定；可參考 Ant Design 6.x 作為企業級基礎）

---

## Color Palette & Roles

### Brand Colors（Omoikane 品牌色提案）

> 品牌故事：思兼神「世界陷入黑暗時，想出重現光明之策」。故以 **深靛藍（智慧、夜）** 為主色，**金色（光明重現）** 為點綴色。

| Name | Hex | Role |
|------|-----|------|
| Primary (Indigo) | `#6366f1` (Dark) / `#4f46e5` (Light) | 主要按鈕、連結、選中狀態 |
| Accent (Gold) | `#f59e0b` | 品牌點綴、強調、Token 增值意象 |
| Success | `#22c55e` | 成功狀態、反饋 |
| Warning | `#f59e0b` | 警告狀態 |
| Error | `#ef4444` (Dark) / `#dc2626` (Light) | 錯誤狀態 |

### Content Background Colors

| Name | Dark Mode | Light Mode | Role |
|------|-----------|------------|------|
| Page Background | `#0a0f1a` | `#e8eaed` | 頁面底層背景 |
| Content Background | `#0f172a` | `#ffffff` | 內容頁容器背景 |
| Container Background | `#1e293b` | `#ffffff` | Table/Card/Tabs 容器 |
| Text Primary | `#f1f5f9` | `#030213` | 主文字顏色 |
| Text Secondary | `#8892a0` | `#64748b` | 次要文字 |

### Shell Colors (外殼 - 固定深色)

| Name | Hex | Role |
|------|-----|------|
| Sider Background | `#1e293b` | 側邊欄背景 |
| Header Background | `#0f172a` | 頂部列背景 |
| Menu Item Color | `#94a3b8` | 選單項目預設文字 |
| Menu Item Hover | `#334155` | 選單項目懸停背景 |
| Menu Item Selected | `#6366f1` | 選單項目選中背景 |
| Menu Selected Text | `#ffffff` | 選單項目選中文字 |
| Logo Color | `#ffffff` | Logo 顏色 |

---

## Typography Rules

**Font Family**:
```
-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, 'Helvetica Neue', Arial, sans-serif
```

**Hierarchy**:
| Element | Size | Weight | Line Height |
|---------|------|--------|-------------|
| Page Title | 20px | 600 | 1.4 |
| Section Title | 16px | 600 | 1.4 |
| Body Text | 14px | 400 | 1.5 |
| Secondary Text | 12px | 400 | 1.4 |
| Small Text | 12px | 400 | 1.4 |

---

## Theme Token Usage Rules（憲法級）

### 優先使用 Token，禁止硬編寫色碼

所有頁面元件的顏色、背景、邊框、陰影，**優先使用 Design Tokens**，禁止直接硬編寫色碼：

```tsx
// ✅ 正確
<div style={{ background: tokens.containerBg, color: tokens.textSecondary }}>

// ❌ 錯誤
<div style={{ background: '#fff', color: '#888' }}>
```

### 自訂顏色的原則

若特殊需求必須使用自訂色碼，必須同時確保深色與淺色主題下的可讀性：

- **文字 vs 背景對比度**：至少 4.5:1（WCAG AA 標準）
- **深色主題禁止使用**：`#fff` 背景 + `#888` 文字（看不見）
- **淺色主題禁止使用**：`#000` 背景 + `#333` 文字（沒對比）
- **建議做法**：使用 `rgba(255,255,255,0.85)` 在深色背景上，`rgba(0,0,0,0.85)` 在淺色背景上

### 簡易判斷方式

```
切換到深色主題 → 頁面上所有文字和背景都應該清楚可讀
如果有任何文字「消失」或「刺眼」 → 表示沒有遵循 Token 規則
```

---

## Component Stylings

### Buttons

**Primary Button**:
- Dark: Background `#6366f1`, Hover `#4f46e5`, Text `#ffffff`
- Light: Background `#4f46e5`, Hover `#4338ca`, Text `#ffffff`

**Accent (Gold) Button**（Token 交易、增值情境）:
- Background `#f59e0b`, Hover `#d97706`, Text `#030213`

**Link Button**:
- Color `#6366f1`, Hover underline

### Cards

**Border Radius**: `10px`

### Form Inputs

- Border Radius: `10px`
- Focus Border: `#6366f1`

### Tables

- Header Background: `#1a2235` (Dark) / `#f0f4ff` (Light)
- Row Hover: `#1a2744` (Dark) / `#e6f0ff` (Light)

---

## Layout Principles

### Content Spacing Scale

| Token | Value |
|-------|-------|
| xs | 4px |
| sm | 8px |
| md | 16px |
| lg | 24px |
| xl | 32px |
| 2xl | 48px |

### Grid System

- Content Max Width: `1200px`
- Sidebar Width: `256px` (collapsible to `80px`)
- Header Height: `64px`

---

## Responsive Behavior

### Breakpoints

| Name | Width | Description |
|------|-------|-------------|
| xs | < 576px | Mobile |
| sm | 576px - 768px | Tablet Portrait |
| md | 768px - 992px | Tablet Landscape |
| lg | 992px - 1200px | Desktop |
| xl | > 1200px | Large Desktop |

### Touch Targets

- Minimum: `44px × 44px`
- Button padding: `12px 24px`

---

## Do's and Don'ts

### ✅ DO

- 使用集中式 theme tokens 取得當前主題樣式
- 支援 `ThemeMode: 'light' | 'dark' | 'system'` 三種模式
- 品牌金色僅用於強調與點綴，不用於大面積背景
- 深色主題下使用白色/高亮文字，淺色主題下使用深色文字

### ❌ DON'T

- 不要硬編碼顏色值，應使用 tokens
- 不要直接修改 Shell 層的樣式（固定深色）
- 不要假設內容區一定是亮色或暗色
- 不要忽略 `system` 主題偏好設定

---

## Agent Prompt Guide

### Quick Color Reference

```markdown
# Omoikane Theme Tokens

## Dark Mode (Default Shell + Dark Content)
Primary: #6366f1
Accent:  #f59e0b
Background: #0f172a
Text: #f1f5f9
Surface: #1e293b

## Light Mode (Shell + Light Content)
Primary: #4f46e5
Accent:  #f59e0b
Background: #ffffff
Text: #030213
Surface: #e8eaed

## Shell (Fixed)
Sider: #1e293b
Header: #0f172a
Menu Selected: #6366f1
```