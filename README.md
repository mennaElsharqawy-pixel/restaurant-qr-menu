# Luxury Restaurant Menu

Foundation setup for a premium bilingual (Arabic & English) interactive restaurant menu website.

## Tech Stack
- **React 18** + **Vite 6** (JavaScript)
- **Modern CSS** with design tokens (`tokens.css`) and native RTL/LTR logical properties
- **Framer Motion** for refined luxury transitions and motion preferences (`reducedMotion="user"`)
- **Lucide React** for crisp minimal iconography
- **Free Google Fonts**: *Cormorant Garamond* & *Inter* (English), *Amiri* & *Cairo* (Arabic)
- **Three.js**: Reserved for optional future 3D ambient/hero visuals (not installed yet)

## Project Structure
```text
luxury-restaurant-menu/
├── index.html
├── package.json
├── vite.config.js
└── src/
    ├── main.jsx
    ├── App.jsx
    ├── App.css
    ├── styles/          # Design tokens, global reset, animations
    ├── i18n/            # Bilingual dictionary & LanguageContext (EN/AR, LTR/RTL)
    ├── motion/          # Shared Framer Motion easing & reveal variants
    ├── hooks/           # useDocumentMeta
    ├── utils/           # cn class name utility
    ├── data/            # Reserved for future menu datasets
    └── components/
        ├── ui/          # Button, Badge, Card, Divider, SectionHeading
        ├── layout/      # Container, Header, Footer
        ├── common/      # BrandMark, LanguageToggle
        └── menu/        # MenuCategoryNav, MenuItemCard, MenuSection
```

## Getting Started
```bash
npm install
npm run dev
```

Open the local URL shown by Vite (default: `http://localhost:5173`).

## Scope of Phase 01
- Clean React + Vite project setup and modular architecture
- Dark luxury theme (obsidian black, champagne gold, burnt orange)
- Working Arabic/English language switcher with automatic `dir` (`rtl`/`ltr`) and font pairing updates
- Reusable UI, layout, navigation, and menu-card primitives
- No full website content, no shopping cart, no checkout, and no paid services
