# 10. Aurora Design System & Aesthetics

> **Minimalist Dark Aesthetics, Color Tokens, Glassmorphism, and Typography**

---

## 🎨 Design Philosophy

GitVerse is styled using the custom **Aurora Design System**: an ultra-refined, minimalist dark aesthetic engineered to feel like an authentic developer workstation instrument.

```mermaid
graph LR
    OLED[OLED Pure Black] --> Cards[Glassmorphic Surfaces]
    Cards --> Accents[Gold & Amber Energy]
    Accents --> Mono[JetBrains Monospace Precision]
```

### Core Tenets
1. **OLED Immersion**: True black backgrounds (`#0a0a0c`) conserve battery on OLED screens and minimize eye fatigue during late-night hacking sessions.
2. **Glassmorphism with Intent**: Surfaces use semi-transparent dark fills with subtle 1px border highlights and backdrop blurs to establish hierarchical depth.
3. **Gold & Amber Accents**: Restrained use of warm metallic accents (`#ffd700`, `#d97706`) evokes prestige and achievement without loud, distracting colors.
4. **Monospace Precision**: Critical numerical metrics, commands, hashes, and deltas render in crisp monospace typography (`JetBrains Mono`).

---

## 🌈 Color Palette Tokens

```css
:root {
  /* Surfaces & Backgrounds */
  --bg-primary: #0a0a0c;
  --bg-secondary: #121216;
  --bg-card: rgba(255, 255, 255, 0.03);
  --bg-card-hover: rgba(255, 255, 255, 0.06);

  /* Borders & Dividers */
  --border-subtle: rgba(255, 255, 255, 0.08);
  --border-card: rgba(255, 255, 255, 0.12);
  --border-accent: rgba(255, 215, 0, 0.35);

  /* Typography */
  --text-primary: #f8fafc;
  --text-secondary: #94a3b8;
  --text-muted: #64748b;

  /* Accent Colors */
  --gold-primary: #ffd700;
  --gold-muted: #d4af37;
  --amber-primary: #d97706;
  --amber-glow: rgba(217, 119, 6, 0.15);
}
```

---

## 🔤 Typography & Hierarchy

- **Display & Headings**: `Inter`, `-apple-system`, `BlinkMacSystemFont`, `sans-serif`
  - Font weight: `700` (Bold) or `600` (Semi-bold)
  - Letter spacing: `-0.025em` (Tight tracking for modern punchy headings)
- **Data & Metrics**: `JetBrains Mono`, `ui-monospace`, `monospace`
  - Used for numbers, remaining deltas, commit hashes, code blocks, and CLI snippets.
- **Eyebrow Headers**: Small-caps or tracked uppercase text preceded by a pulse dot:
  ```html
  <div class="eyebrow"><span class="dot">●</span> LIVE ACHIEVEMENT INTELLIGENCE</div>
  ```

---

## 🧩 Component Patterns

### 1. Glassmorphic Achievement Cards
- Background: `rgba(255, 255, 255, 0.03)`
- Backdrop filter: `blur(16px)`
- Border: `1px solid rgba(255, 255, 255, 0.08)`
- Hover transition: `all 0.2s cubic-bezier(0.16, 1, 0.3, 1)` with subtle `translateY(-2px)` elevation.

### 2. The 8-Badge Achievement Strip
A prominent hero showcase featuring all 8 active earnable badges:
- Centered grid with a maximum width of `1080px`.
- Uniform `20px` gap between badge items.
- Identical card sizing and badge title heights to eliminate visual jitter across screen widths.

### 3. Minimalist Action Buttons
- Primary: Solid white background with pure black typography (`#0a0a0c`), high contrast, pill-shaped border radius (`9999px`).
- Secondary: Glassmorphic outline with transparent fill and subtle white text.
