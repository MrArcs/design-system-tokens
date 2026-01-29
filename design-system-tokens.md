# Design System Tokens

> **Single Source of Truth** for Figma ↔ Code synchronization  
> Last Updated: January 2026

---

## Overview

This document defines the complete design token architecture following industry standards (W3C Design Tokens, Figma Variables, Tailwind CSS). All tokens support **Light** and **Dark** themes.

### Token Hierarchy

```
Primitive Tokens (Raw Values)
    ↓
Semantic Tokens (Purpose-Based)
    ↓
Component Tokens (UI-Specific)
```

---

## 1. Primitive Color Palette

### 1.1 Brand Colors

| Token Name | Light Mode | Dark Mode | Figma Variable | CSS Variable | Tailwind Class |
|------------|------------|-----------|----------------|--------------|----------------|
| `brand.primary.50` | `#FDF1F1` | `#180101` | `Brand/Primary/50` | `--brand-primary-50` | `bg-brand-primary-50` |
| `brand.primary.100` | `#FBDFDF` | `#250203` | `Brand/Primary/100` | `--brand-primary-100` | `bg-brand-primary-100` |
| `brand.primary.200` | `#F8C1C2` | `#360505` | `Brand/Primary/200` | `--brand-primary-200` | `bg-brand-primary-200` |
| `brand.primary.300` | `#F59FA0` | `#440708` | `Brand/Primary/300` | `--brand-primary-300` | `bg-brand-primary-300` |
| `brand.primary.400` | `#F37D7E` | `#530B0C` | `Brand/Primary/400` | `--brand-primary-400` | `bg-brand-primary-400` |
| `brand.primary.500` | `#F14F51` | `#5F0E0F` | `Brand/Primary/500` | `--brand-primary-500` | `bg-brand-primary-500` |
| `brand.primary.600` | `#D92D30` | `#6E1213` | `Brand/Primary/600` | `--brand-primary-600` | `bg-brand-primary-600` |
| `brand.primary.700` | `#B52426` | `#7E1618` | `Brand/Primary/700` | `--brand-primary-700` | `bg-brand-primary-700` |
| `brand.primary.800` | `#8F1A1C` | `#B52426` | `Brand/Primary/800` | `--brand-primary-800` | `bg-brand-primary-800` |
| `brand.primary.900` | `#530B0C` | `#B52426` | `Brand/Primary/900` | `--brand-primary-900` | `bg-brand-primary-900` |
| `brand.primary.950` | `#360505` | `#D92D30` | `Brand/Primary/950` | `--brand-primary-950` | `bg-brand-primary-950` |

### 1.2 Accent Colors (Blue)

| Token Name | Light Mode | Dark Mode | Figma Variable | CSS Variable | Tailwind Class |
|------------|------------|-----------|----------------|--------------|----------------|
| `accent.50` | `#EDF4FF` | `#000813` | `Accent/50` | `--accent-50` | `bg-accent-50` |
| `accent.100` | `#DBE9FF` | `#000F1E` | `Accent/100` | `--accent-100` | `bg-accent-100` |
| `accent.200` | `#AFD2FE` | `#01192C` | `Accent/200` | `--accent-200` | `bg-accent-200` |
| `accent.300` | `#82BDFE` | `#01233C` | `Accent/300` | `--accent-300` | `bg-accent-300` |
| `accent.400` | `#3EA9FD` | `#022C49` | `Accent/400` | `--accent-400` | `bg-accent-400` |
| `accent.500` | `#1694E4` | `#023556` | `Accent/500` | `--accent-500` | `bg-accent-500` |
| `accent.600` | `#0E7CC1` | `#053E64` | `Accent/600` | `--accent-600` | `bg-accent-600` |
| `accent.700` | `#0C68A2` | `#054872` | `Accent/700` | `--accent-700` | `bg-accent-700` |
| `accent.800` | `#075383` | `#0C68A2` | `Accent/800` | `--accent-800` | `bg-accent-800` |
| `accent.900` | `#022C49` | `#0C68A2` | `Accent/900` | `--accent-900` | `bg-accent-900` |
| `accent.950` | `#01192C` | `#0E7CC1` | `Accent/950` | `--accent-950` | `bg-accent-950` |

### 1.3 Tertiary Colors (Green)

| Token Name | Light Mode | Dark Mode | Figma Variable | CSS Variable | Tailwind Class |
|------------|------------|-----------|----------------|--------------|----------------|
| `tertiary.50` | `#E3FDE4` | `#2E7D32` | `Tertiary/50` | `--tertiary-50` | `bg-tertiary-50` |
| `tertiary.100` | `#B8FBBA` | `#318536` | `Tertiary/100` | `--tertiary-100` | `bg-tertiary-100` |
| `tertiary.200` | `#63F76A` | `#39963D` | `Tertiary/200` | `--tertiary-200` | `bg-tertiary-200` |
| `tertiary.300` | `#59E160` | `#3FA444` | `Tertiary/300` | `--tertiary-300` | `bg-tertiary-300` |
| `tertiary.400` | `#50CB56` | `#47B64C` | `Tertiary/400` | `--tertiary-400` | `bg-tertiary-400` |
| `tertiary.500` | `#47B64C` | `#4EC855` | `Tertiary/500` | `--tertiary-500` | `bg-tertiary-500` |
| `tertiary.600` | `#3FA444` | `#55D75C` | `Tertiary/600` | `--tertiary-600` | `bg-tertiary-600` |
| `tertiary.700` | `#36903B` | `#5DEA64` | `Tertiary/700` | `--tertiary-700` | `bg-tertiary-700` |
| `tertiary.800` | `#2E7D32` | `#7DFA82` | `Tertiary/800` | `--tertiary-800` | `bg-tertiary-800` |
| `tertiary.900` | `#133F16` | `#C4FCC6` | `Tertiary/900` | `--tertiary-900` | `bg-tertiary-900` |
| `tertiary.950` | `#08250A` | `#E3FDE4` | `Tertiary/950` | `--tertiary-950` | `bg-tertiary-950` |

### 1.4 Neutral Colors (Greyscale)

| Token Name | Light Mode | Dark Mode | Figma Variable | CSS Variable | Tailwind Class |
|------------|------------|-----------|----------------|--------------|----------------|
| `neutral.00` | `#FFFFFF` | `#0A0B0C` | `Neutral/00` | `--neutral-00` | `bg-neutral-00` |
| `neutral.50` | `#F8F9FA` | `#161819` | `Neutral/50` | `--neutral-50` | `bg-neutral-50` |
| `neutral.100` | `#F2F4F5` | `#191C1D` | `Neutral/100` | `--neutral-100` | `bg-neutral-100` |
| `neutral.200` | `#E5E9EB` | `#25282A` | `Neutral/200` | `--neutral-200` | `bg-neutral-200` |
| `neutral.300` | `#D5DBDE` | `#2F3335` | `Neutral/300` | `--neutral-300` | `bg-neutral-300` |
| `neutral.400` | `#C8D0D5` | `#3C4043` | `Neutral/400` | `--neutral-400` | `bg-neutral-400` |
| `neutral.500` | `#BBC5CB` | `#474C4F` | `Neutral/500` | `--neutral-500` | `bg-neutral-500` |
| `neutral.600` | `#919A9F` | `#6E767A` | `Neutral/600` | `--neutral-600` | `bg-neutral-600` |
| `neutral.700` | `#6A7175` | `#98A2A8` | `Neutral/700` | `--neutral-700` | `bg-neutral-700` |
| `neutral.800` | `#474C4F` | `#C8D0D5` | `Neutral/800` | `--neutral-800` | `bg-neutral-800` |
| `neutral.900` | `#25282A` | `#E2E6E8` | `Neutral/900` | `--neutral-900` | `bg-neutral-900` |
| `neutral.950` | `#161819` | `#FFFFFF` | `Neutral/950` | `--neutral-950` | `bg-neutral-950` |

---

## 2. Semantic Color Tokens

> **Purpose-based tokens** that reference primitive colors. These are the primary tokens for UI development.

### 2.1 Status/Feedback Colors

| Token Name | Purpose | Light Mode | Dark Mode | CSS Variable | Tailwind Class |
|------------|---------|------------|-----------|--------------|----------------|
| `status.success` | Positive actions, confirmations | `#3FA444` | `#55D75C` | `--status-success` | `text-status-success` |
| `status.success.bg` | Success backgrounds | `#E3FDE4` | `#2E7D32` | `--status-success-bg` | `bg-status-success` |
| `status.success.border` | Success borders | `#47B64C` | `#47B64C` | `--status-success-border` | `border-status-success` |
| `status.warning` | Caution, attention needed | `#F59FA0` | `#FFD572` | `--status-warning` | `text-status-warning` |
| `status.warning.bg` | Warning backgrounds | `#FDF1F1` | `#440708` | `--status-warning-bg` | `bg-status-warning` |
| `status.warning.border` | Warning borders | `#F37D7E` | `#B52426` | `--status-warning-border` | `border-status-warning` |
| `status.error` | Errors, destructive actions | `#D92D30` | `#D92D30` | `--status-error` | `text-status-error` |
| `status.error.bg` | Error backgrounds | `#FBDFDF` | `#360505` | `--status-error-bg` | `bg-status-error` |
| `status.error.border` | Error borders | `#F14F51` | `#B52426` | `--status-error-border` | `border-status-error` |
| `status.info` | Informational messages | `#1694E4` | `#3EA9FD` | `--status-info` | `text-status-info` |
| `status.info.bg` | Info backgrounds | `#EDF4FF` | `#022C49` | `--status-info-bg` | `bg-status-info` |
| `status.info.border` | Info borders | `#82BDFE` | `#0C68A2` | `--status-info-border` | `border-status-info` |
| `status.disabled` | Disabled states | `#BBC5CB` | `#474C4F` | `--status-disabled` | `text-status-disabled` |
| `status.disabled.bg` | Disabled backgrounds | `#F2F4F5` | `#25282A` | `--status-disabled-bg` | `bg-status-disabled` |

### 2.2 Text Colors

| Token Name | Purpose | Light Mode | Dark Mode | CSS Variable | Tailwind Class |
|------------|---------|------------|-----------|--------------|----------------|
| `text.primary` | Main body text | `#3D3E3C` | `#FFFFFF` | `--text-primary` | `text-primary` |
| `text.secondary` | Secondary/supporting text | `#18345F` | `#E2E6E8` | `--text-secondary` | `text-secondary` |
| `text.tertiary` | Tertiary/helper text | `#6A7175` | `#98A2A8` | `--text-tertiary` | `text-tertiary` |
| `text.muted` | Muted/placeholder text | `#919A9F` | `#6E767A` | `--text-muted` | `text-muted` |
| `text.disabled` | Disabled text | `#BBC5CB` | `#474C4F` | `--text-disabled` | `text-disabled` |
| `text.inverse` | Text on dark/light backgrounds | `#FFFFFF` | `#161819` | `--text-inverse` | `text-inverse` |
| `text.link` | Hyperlinks | `#0C68A2` | `#3EA9FD` | `--text-link` | `text-link` |
| `text.link.hover` | Hyperlink hover state | `#075383` | `#82BDFE` | `--text-link-hover` | `hover:text-link-hover` |
| `text.brand` | Brand-colored text | `#670F11` | `#D92D30` | `--text-brand` | `text-brand` |

### 2.3 Background Colors

| Token Name | Purpose | Light Mode | Dark Mode | CSS Variable | Tailwind Class |
|------------|---------|------------|-----------|--------------|----------------|
| `bg.primary` | Main page background | `#FFFFFF` | `#12161F` | `--bg-primary` | `bg-primary` |
| `bg.secondary` | Secondary/card backgrounds | `#F5F4F5` | `#191C1D` | `--bg-secondary` | `bg-secondary` |
| `bg.tertiary` | Tertiary/nested backgrounds | `#F2F4F5` | `#25282A` | `--bg-tertiary` | `bg-tertiary` |
| `bg.elevated` | Elevated surfaces (modals, dropdowns) | `#FFFFFF` | `#2F3335` | `--bg-elevated` | `bg-elevated` |
| `bg.overlay` | Overlay/scrim backgrounds | `rgba(0,0,0,0.2)` | `rgba(0,0,0,0.5)` | `--bg-overlay` | `bg-overlay` |
| `bg.inverse` | Inverse backgrounds | `#25282A` | `#F8F9FA` | `--bg-inverse` | `bg-inverse` |
| `bg.brand` | Brand-colored backgrounds | `rgba(103,15,17,0.2)` | `rgba(103,15,17,0.2)` | `--bg-brand` | `bg-brand` |
| `bg.brand.solid` | Solid brand backgrounds | `#670F11` | `#670F11` | `--bg-brand-solid` | `bg-brand-solid` |
| `bg.accent` | Accent backgrounds | `#A13032` | `#C03335` | `--bg-accent` | `bg-accent` |

### 2.4 Border Colors

| Token Name | Purpose | Light Mode | Dark Mode | CSS Variable | Tailwind Class |
|------------|---------|------------|-----------|--------------|----------------|
| `border.default` | Default borders | `#E0DEDE` | `#283553` | `--border-default` | `border-default` |
| `border.subtle` | Subtle/light borders | `#E5E9EB` | `#2F3335` | `--border-subtle` | `border-subtle` |
| `border.strong` | Strong/emphasized borders | `#C8D0D5` | `#474C4F` | `--border-strong` | `border-strong` |
| `border.focus` | Focus ring borders | `#A13032` | `#C03335` | `--border-focus` | `border-focus` |
| `border.disabled` | Disabled borders | `#D5DBDE` | `#3C4043` | `--border-disabled` | `border-disabled` |
| `border.brand` | Brand-colored borders | `#670F11` | `#D92D30` | `--border-brand` | `border-brand` |

### 2.5 Interactive Colors

| Token Name | Purpose | Light Mode | Dark Mode | CSS Variable | Tailwind Class |
|------------|---------|------------|-----------|--------------|----------------|
| `interactive.primary` | Primary buttons/actions | `#670F11` | `#C03335` | `--interactive-primary` | `bg-interactive-primary` |
| `interactive.primary.hover` | Primary hover state | `#8F1A1C` | `#D92D30` | `--interactive-primary-hover` | `hover:bg-interactive-primary-hover` |
| `interactive.primary.active` | Primary active/pressed state | `#530B0C` | `#B52426` | `--interactive-primary-active` | `active:bg-interactive-primary-active` |
| `interactive.secondary` | Secondary buttons/actions | `#E5E9EB` | `#25282A` | `--interactive-secondary` | `bg-interactive-secondary` |
| `interactive.secondary.hover` | Secondary hover state | `#D5DBDE` | `#2F3335` | `--interactive-secondary-hover` | `hover:bg-interactive-secondary-hover` |
| `interactive.secondary.active` | Secondary active state | `#C8D0D5` | `#3C4043` | `--interactive-secondary-active` | `active:bg-interactive-secondary-active` |
| `interactive.ghost` | Ghost/transparent buttons | `transparent` | `transparent` | `--interactive-ghost` | `bg-interactive-ghost` |
| `interactive.ghost.hover` | Ghost hover state | `#F2F4F5` | `#25282A` | `--interactive-ghost-hover` | `hover:bg-interactive-ghost-hover` |

---

## 3. Component-Specific Tokens

### 3.1 Button Tokens

| Token Name | Purpose | Light Mode | Dark Mode | CSS Variable |
|------------|---------|------------|-----------|--------------|
| `button.primary.bg` | Primary button background | `#670F11` | `#C03335` | `--button-primary-bg` |
| `button.primary.text` | Primary button text | `#FFFFFF` | `#FFFFFF` | `--button-primary-text` |
| `button.primary.border` | Primary button border | `#670F11` | `#C03335` | `--button-primary-border` |
| `button.secondary.bg` | Secondary button background | `#E0E0E0` | `#12161F` | `--button-secondary-bg` |
| `button.secondary.text` | Secondary button text | `#C03335` | `#FFFFFF` | `--button-secondary-text` |
| `button.secondary.border` | Secondary button border | `#C0C0C0` | `#29527E` | `--button-secondary-border` |
| `button.ghost.bg` | Ghost button background | `transparent` | `transparent` | `--button-ghost-bg` |
| `button.ghost.text` | Ghost button text | `#670F11` | `#C03335` | `--button-ghost-text` |
| `button.destructive.bg` | Destructive button background | `#D92D30` | `#D92D30` | `--button-destructive-bg` |
| `button.destructive.text` | Destructive button text | `#FFFFFF` | `#FFFFFF` | `--button-destructive-text` |
| `button.disabled.bg` | Disabled button background | `#E5E9EB` | `#25282A` | `--button-disabled-bg` |
| `button.disabled.text` | Disabled button text | `#919A9F` | `#6E767A` | `--button-disabled-text` |

### 3.2 Input/Field Tokens

| Token Name | Purpose | Light Mode | Dark Mode | CSS Variable |
|------------|---------|------------|-----------|--------------|
| `input.bg` | Input background | `#F7FBFF` | `#0D1317` | `--input-bg` |
| `input.text` | Input text | `#3D3E3C` | `#FFFFFF` | `--input-text` |
| `input.placeholder` | Input placeholder | `#8897AD` | `#8897AD` | `--input-placeholder` |
| `input.border` | Input border | `#D4D7E3` | `#2C324A` | `--input-border` |
| `input.border.focus` | Input focus border | `#A13032` | `#C03335` | `--input-border-focus` |
| `input.border.error` | Input error border | `#D92D30` | `#D92D30` | `--input-border-error` |
| `input.label` | Input label text | `#0C1421` | `#FFFFFF` | `--input-label` |
| `input.helper` | Input helper text | `#6A7175` | `#98A2A8` | `--input-helper` |
| `input.disabled.bg` | Disabled input background | `#F2F4F5` | `#191C1D` | `--input-disabled-bg` |
| `input.disabled.text` | Disabled input text | `#919A9F` | `#6E767A` | `--input-disabled-text` |

### 3.3 Card Tokens

| Token Name | Purpose | Light Mode | Dark Mode | CSS Variable |
|------------|---------|------------|-----------|--------------|
| `card.bg` | Card background | `#FFFFFF` | `#12161F` | `--card-bg` |
| `card.border` | Card border | `#E0DEDE` | `#283553` | `--card-border` |
| `card.shadow` | Card shadow | `0 1px 3px rgba(0,0,0,0.1)` | `0 1px 3px rgba(0,0,0,0.3)` | `--card-shadow` |
| `card.header.bg` | Card header background | `#F5F4F5` | `#191C1D` | `--card-header-bg` |
| `card.footer.bg` | Card footer background | `#F8F9FA` | `#161819` | `--card-footer-bg` |

### 3.4 Navigation Tokens

| Token Name | Purpose | Light Mode | Dark Mode | CSS Variable |
|------------|---------|------------|-----------|--------------|
| `nav.bg` | Navigation background | `#FFFFFF` | `#12161F` | `--nav-bg` |
| `nav.item.text` | Navigation item text | `#3D3E3C` | `#FFFFFF` | `--nav-item-text` |
| `nav.item.hover` | Navigation item hover | `#F5F4F5` | `#252D3F` | `--nav-item-hover` |
| `nav.item.active` | Navigation item active | `#EDEDED` | `#252D3F` | `--nav-item-active` |
| `nav.item.active.text` | Active item text | `#670F11` | `#C03335` | `--nav-item-active-text` |
| `nav.divider` | Navigation divider | `#E0DEDE` | `#283553` | `--nav-divider` |

### 3.5 Table Tokens

| Token Name | Purpose | Light Mode | Dark Mode | CSS Variable |
|------------|---------|------------|-----------|--------------|
| `table.header.bg` | Table header background | `#F5F4F5` | `#191C1D` | `--table-header-bg` |
| `table.header.text` | Table header text | `#18345F` | `#E2E6E8` | `--table-header-text` |
| `table.row.bg` | Table row background | `#FFFFFF` | `#12161F` | `--table-row-bg` |
| `table.row.alt` | Alternating row background | `#F8F9FA` | `#161819` | `--table-row-alt` |
| `table.row.hover` | Row hover background | `#F2F4F5` | `#25282A` | `--table-row-hover` |
| `table.row.selected` | Selected row background | `#EDF4FF` | `#022C49` | `--table-row-selected` |
| `table.border` | Table border | `#E5E9EB` | `#2F3335` | `--table-border` |

---

## 4. Typography Tokens

### 4.1 Font Families

| Token Name | Value | CSS Variable | Tailwind Class |
|------------|-------|--------------|----------------|
| `font.primary` | `'Inter Variable', sans-serif` | `--font-primary` | `font-sans` |
| `font.secondary` | `'Mulish', sans-serif` | `--font-secondary` | `font-mulish` |
| `font.mono` | `'JetBrains Mono', monospace` | `--font-mono` | `font-mono` |

### 4.2 Font Weights

| Token Name | Value | CSS Variable | Tailwind Class |
|------------|-------|--------------|----------------|
| `font.weight.light` | `300` | `--font-weight-light` | `font-light` |
| `font.weight.regular` | `400` | `--font-weight-regular` | `font-normal` |
| `font.weight.medium` | `500` | `--font-weight-medium` | `font-medium` |
| `font.weight.semibold` | `600` | `--font-weight-semibold` | `font-semibold` |
| `font.weight.bold` | `700` | `--font-weight-bold` | `font-bold` |
| `font.weight.extrabold` | `800` | `--font-weight-extrabold` | `font-extrabold` |

### 4.3 Font Sizes

| Token Name | Size | Line Height | CSS Variable | Tailwind Class |
|------------|------|-------------|--------------|----------------|
| `font.size.xs` | `12px` | `16px` | `--font-size-xs` | `text-xs` |
| `font.size.sm` | `14px` | `20px` | `--font-size-sm` | `text-sm` |
| `font.size.base` | `16px` | `24px` | `--font-size-base` | `text-base` |
| `font.size.lg` | `18px` | `28px` | `--font-size-lg` | `text-lg` |
| `font.size.xl` | `20px` | `28px` | `--font-size-xl` | `text-xl` |
| `font.size.2xl` | `24px` | `32px` | `--font-size-2xl` | `text-2xl` |
| `font.size.3xl` | `30px` | `36px` | `--font-size-3xl` | `text-3xl` |
| `font.size.4xl` | `36px` | `40px` | `--font-size-4xl` | `text-4xl` |
| `font.size.5xl` | `48px` | `48px` | `--font-size-5xl` | `text-5xl` |

---

## 5. Spacing Tokens

| Token Name | Value | CSS Variable | Tailwind Class |
|------------|-------|--------------|----------------|
| `spacing.0` | `0px` | `--spacing-0` | `p-0`, `m-0`, `gap-0` |
| `spacing.0.5` | `2px` | `--spacing-0-5` | `p-0.5`, `m-0.5`, `gap-0.5` |
| `spacing.1` | `4px` | `--spacing-1` | `p-1`, `m-1`, `gap-1` |
| `spacing.1.5` | `6px` | `--spacing-1-5` | `p-1.5`, `m-1.5`, `gap-1.5` |
| `spacing.2` | `8px` | `--spacing-2` | `p-2`, `m-2`, `gap-2` |
| `spacing.2.5` | `10px` | `--spacing-2-5` | `p-2.5`, `m-2.5`, `gap-2.5` |
| `spacing.3` | `12px` | `--spacing-3` | `p-3`, `m-3`, `gap-3` |
| `spacing.3.5` | `14px` | `--spacing-3-5` | `p-3.5`, `m-3.5`, `gap-3.5` |
| `spacing.4` | `16px` | `--spacing-4` | `p-4`, `m-4`, `gap-4` |
| `spacing.5` | `20px` | `--spacing-5` | `p-5`, `m-5`, `gap-5` |
| `spacing.6` | `24px` | `--spacing-6` | `p-6`, `m-6`, `gap-6` |
| `spacing.7` | `28px` | `--spacing-7` | `p-7`, `m-7`, `gap-7` |
| `spacing.8` | `32px` | `--spacing-8` | `p-8`, `m-8`, `gap-8` |
| `spacing.9` | `36px` | `--spacing-9` | `p-9`, `m-9`, `gap-9` |
| `spacing.10` | `40px` | `--spacing-10` | `p-10`, `m-10`, `gap-10` |
| `spacing.11` | `44px` | `--spacing-11` | `p-11`, `m-11`, `gap-11` |
| `spacing.12` | `48px` | `--spacing-12` | `p-12`, `m-12`, `gap-12` |
| `spacing.14` | `56px` | `--spacing-14` | `p-14`, `m-14`, `gap-14` |
| `spacing.16` | `64px` | `--spacing-16` | `p-16`, `m-16`, `gap-16` |
| `spacing.20` | `80px` | `--spacing-20` | `p-20`, `m-20`, `gap-20` |
| `spacing.24` | `96px` | `--spacing-24` | `p-24`, `m-24`, `gap-24` |

---

## 6. Border Radius Tokens

| Token Name | Value | CSS Variable | Tailwind Class |
|------------|-------|--------------|----------------|
| `radius.none` | `0px` | `--radius-none` | `rounded-none` |
| `radius.sm` | `6px` | `--radius-sm` | `rounded-sm` |
| `radius.md` | `8px` | `--radius-md` | `rounded-md` |
| `radius.lg` | `10px` | `--radius-lg` | `rounded-lg` |
| `radius.xl` | `14px` | `--radius-xl` | `rounded-xl` |
| `radius.2xl` | `18px` | `--radius-2xl` | `rounded-2xl` |
| `radius.3xl` | `22px` | `--radius-3xl` | `rounded-3xl` |
| `radius.full` | `9999px` | `--radius-full` | `rounded-full` |

---

## 7. Shadow Tokens

| Token Name | Value | CSS Variable | Tailwind Class |
|------------|-------|--------------|----------------|
| `shadow.none` | `none` | `--shadow-none` | `shadow-none` |
| `shadow.sm` | `0 1px 2px rgba(0,0,0,0.05)` | `--shadow-sm` | `shadow-sm` |
| `shadow.md` | `0 4px 6px -1px rgba(0,0,0,0.1)` | `--shadow-md` | `shadow-md` |
| `shadow.lg` | `0 10px 15px -3px rgba(0,0,0,0.1)` | `--shadow-lg` | `shadow-lg` |
| `shadow.xl` | `0 20px 25px -5px rgba(0,0,0,0.1)` | `--shadow-xl` | `shadow-xl` |
| `shadow.2xl` | `0 25px 50px -12px rgba(0,0,0,0.25)` | `--shadow-2xl` | `shadow-2xl` |
| `shadow.inner` | `inset 0 2px 4px rgba(0,0,0,0.05)` | `--shadow-inner` | `shadow-inner` |

---

## 8. Z-Index Tokens

| Token Name | Value | CSS Variable | Tailwind Class |
|------------|-------|--------------|----------------|
| `z.auto` | `auto` | `--z-auto` | `z-auto` |
| `z.0` | `0` | `--z-0` | `z-0` |
| `z.10` | `10` | `--z-10` | `z-10` |
| `z.20` | `20` | `--z-20` | `z-20` |
| `z.30` | `30` | `--z-30` | `z-30` |
| `z.40` | `40` | `--z-40` | `z-40` |
| `z.50` | `50` | `--z-50` | `z-50` |
| `z.dropdown` | `1000` | `--z-dropdown` | `z-[1000]` |
| `z.sticky` | `1020` | `--z-sticky` | `z-[1020]` |
| `z.fixed` | `1030` | `--z-fixed` | `z-[1030]` |
| `z.modal-backdrop` | `1040` | `--z-modal-backdrop` | `z-[1040]` |
| `z.modal` | `1050` | `--z-modal` | `z-[1050]` |
| `z.popover` | `1060` | `--z-popover` | `z-[1060]` |
| `z.tooltip` | `1070` | `--z-tooltip` | `z-[1070]` |
| `z.toast` | `1080` | `--z-toast` | `z-[1080]` |

---

## 9. Animation Tokens

| Token Name | Value | CSS Variable | Tailwind Class |
|------------|-------|--------------|----------------|
| `duration.instant` | `0ms` | `--duration-instant` | `duration-0` |
| `duration.fast` | `100ms` | `--duration-fast` | `duration-100` |
| `duration.normal` | `200ms` | `--duration-normal` | `duration-200` |
| `duration.slow` | `300ms` | `--duration-slow` | `duration-300` |
| `duration.slower` | `500ms` | `--duration-slower` | `duration-500` |
| `easing.linear` | `linear` | `--easing-linear` | `ease-linear` |
| `easing.in` | `cubic-bezier(0.4, 0, 1, 1)` | `--easing-in` | `ease-in` |
| `easing.out` | `cubic-bezier(0, 0, 0.2, 1)` | `--easing-out` | `ease-out` |
| `easing.in-out` | `cubic-bezier(0.4, 0, 0.2, 1)` | `--easing-in-out` | `ease-in-out` |

---

## 10. Breakpoint Tokens

| Token Name | Value | CSS Variable | Tailwind Prefix |
|------------|-------|--------------|-----------------|
| `breakpoint.sm` | `640px` | `--breakpoint-sm` | `sm:` |
| `breakpoint.md` | `768px` | `--breakpoint-md` | `md:` |
| `breakpoint.lg` | `1024px` | `--breakpoint-lg` | `lg:` |
| `breakpoint.xl` | `1280px` | `--breakpoint-xl` | `xl:` |
| `breakpoint.2xl` | `1536px` | `--breakpoint-2xl` | `2xl:` |

---

## 11. Figma Variable Structure

### Recommended Figma Collection Structure

```
📁 Design Tokens
├── 📁 Primitives
│   ├── 📁 Brand (Red scale)
│   ├── 📁 Accent (Blue scale)
│   ├── 📁 Tertiary (Green scale)
│   └── 📁 Neutral (Greyscale)
├── 📁 Semantic
│   ├── 📁 Text
│   ├── 📁 Background
│   ├── 📁 Border
│   ├── 📁 Status
│   └── 📁 Interactive
├── 📁 Component
│   ├── 📁 Button
│   ├── 📁 Input
│   ├── 📁 Card
│   ├── 📁 Navigation
│   └── 📁 Table
└── 📁 Layout
    ├── 📁 Spacing
    ├── 📁 Radius
    └── 📁 Shadow
```

### Figma Variable Modes

| Mode Name | Description |
|-----------|-------------|
| `Light Mode` | Default light theme values |
| `Dark Mode` | Dark theme values |

---

## 12. Token Naming Conventions

### Rules

1. **Use dot notation** for hierarchy: `category.subcategory.variant`
2. **Use lowercase** with hyphens for CSS variables: `--category-subcategory-variant`
3. **Use camelCase** for JavaScript/TypeScript: `category.subcategory.variant`
4. **Semantic names** over visual names: `text.primary` not `text.black`
5. **State suffixes** for interactive states: `.hover`, `.active`, `.focus`, `.disabled`

### Examples

| ✅ Good | ❌ Bad |
|---------|--------|
| `text.primary` | `text.black` |
| `bg.secondary` | `bg.gray-100` |
| `status.error` | `color.red` |
| `button.primary.hover` | `button.red.light` |
| `border.focus` | `border.blue` |

---

## 13. Figma Designer Worksheet

> **Instructions for UI/UX Designers**: Fill in the hex values for each token in both Light and Dark modes.

### Brand Colors Worksheet

| Token | Light Mode Hex | Dark Mode Hex | Notes |
|-------|----------------|---------------|-------|
| `brand.primary.500` | | | Main brand color |
| `brand.primary.600` | | | Hover state |
| `brand.primary.700` | | | Active state |
| `brand.primary.400` | | | Light variant |
| `brand.primary.300` | | | Lighter variant |

### Status Colors Worksheet

| Token | Light Mode Hex | Dark Mode Hex | Notes |
|-------|----------------|---------------|-------|
| `status.success` | | | Success text/icons |
| `status.success.bg` | | | Success backgrounds |
| `status.warning` | | | Warning text/icons |
| `status.warning.bg` | | | Warning backgrounds |
| `status.error` | | | Error text/icons |
| `status.error.bg` | | | Error backgrounds |
| `status.info` | | | Info text/icons |
| `status.info.bg` | | | Info backgrounds |

### Text Colors Worksheet

| Token | Light Mode Hex | Dark Mode Hex | Notes |
|-------|----------------|---------------|-------|
| `text.primary` | | | Main body text |
| `text.secondary` | | | Supporting text |
| `text.tertiary` | | | Helper text |
| `text.muted` | | | Placeholder text |
| `text.disabled` | | | Disabled text |
| `text.inverse` | | | Text on dark/light bg |
| `text.link` | | | Hyperlinks |

### Background Colors Worksheet

| Token | Light Mode Hex | Dark Mode Hex | Notes |
|-------|----------------|---------------|-------|
| `bg.primary` | | | Main page background |
| `bg.secondary` | | | Card backgrounds |
| `bg.tertiary` | | | Nested backgrounds |
| `bg.elevated` | | | Modals, dropdowns |
| `bg.overlay` | | | Scrim/overlay |

---

## 14. Implementation Checklist

### For Developers

- [ ] CSS custom properties defined in `src/index.css`
- [ ] TypeScript token exports in `src/lib/design-tokens.ts`
- [ ] Tailwind theme extended with custom colors
- [ ] Dark mode variant configured (`@custom-variant dark`)
- [ ] Component library using semantic tokens

### For Designers

- [ ] Figma Variables created with Light/Dark modes
- [ ] Variables organized in collections (Primitives, Semantic, Component)
- [ ] Components using variables (not hardcoded colors)
- [ ] Design system documentation updated
- [ ] Handoff notes include token references

---

## 15. Version History

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | Jan 2026 | Initial design system tokens |

---

## References

- [W3C Design Tokens Format](https://design-tokens.github.io/community-group/format/)
- [Figma Variables Documentation](https://help.figma.com/hc/en-us/articles/15339657135383-Guide-to-variables-in-Figma)
- [Tailwind CSS Theming](https://tailwindcss.com/docs/theme)
- [Shadcn UI Theming](https://ui.shadcn.com/docs/theming)
