# Cursor Landing Page Clone

A pixel-perfect recreation of the Cursor AI code editor landing page built with pure HTML and CSS. This project demonstrates modern web design principles, responsive layouts, and efficient CSS architecture using CSS custom properties (variables).

![Cursor Landing Page](assets/readme.png)

## 🎯 Project Overview

This is a complete frontend recreation of the Cursor landing page, featuring a dark theme design with smooth animations, responsive layouts, and a clean, modern UI. The project uses semantic HTML5 and modern CSS3 with CSS variables for easy theming and maintenance.

## 📋 Sections Recreated

The landing page includes the following sections:

### 1. **Header/Navigation**
   - Sticky navigation bar with logo
   - Navigation menu with dropdown (Resources)
   - Sign in and Download buttons
   - Responsive design

### 2. **Hero Section**
   - Main headline with call-to-action
   - Large hero image
   - Download button

### 3. **Brand Logos Section**
   - Trusted by section
   - 8 brand logos (Stripe, OpenAI, Linear, Datadog, NVIDIA, Figma, Ramp, Adobe)

### 4. **Feature Showcase Sections**
   - **Agent Feature**: "Agent turns ideas into code"
   - **Autocomplete Feature**: "Magically accurate autocomplete"
   - **Ecosystem Feature**: "Everywhere software gets built"
   - Each with preview images and descriptions

### 5. **Testimonials Section**
   - Grid layout with 6 testimonials
   - Quotes from industry leaders:
     - Diana Hu (Y Combinator)
     - shadcn (Creator of shadcn/ui)
     - Andrej Karpathy (Eureka Labs)
     - Patrick Collison (Stripe)
     - ThePrimeagen
     - Greg Brockman (OpenAI)

### 6. **New Features Section**
   - Three feature cards:
     - Access the best models
     - Complete codebase understanding
     - Develop enduring software

### 7. **Changelog Section**
   - Version history cards
   - Latest updates and features

### 8. **Team Section**
   - Company mission statement
   - Team photo

### 9. **Recent Highlights Section**
   - Blog post previews
   - Product and research updates

### 10. **Call-to-Action Section**
   - Final download prompt

### 11. **Footer**
   - Multi-column navigation links
   - Theme switcher (System/Light/Dark)
   - Language selector
   - Social media links
   - Legal information

## 🎨 Colors Used

The project uses a comprehensive color system defined as CSS variables:

### Primary Colors
- **Background**: `#14120b` (`--color-theme-bg`)
- **Foreground/Text**: `#edecec` (`--color-theme-fg`)
- **Secondary Text**: `#d7d6d5` (`--color-theme-fg-02`)

### Card Colors
- **Card Background**: `#1b1913` (`--color-theme-card-hex`)
- **Card Variant 1**: `#1d1b15` (`--color-theme-card-01-hex`)
- **Card Variant 2**: `#201e18` (`--color-theme-card-02-hex`)
- **Card Variant 3**: `#26241e` (`--color-theme-card-03-hex`)
- **Card Variant 4**: `#2b2923` (`--color-theme-card-04-hex`)

### Accent Colors
- **Accent Orange**: `#f54e00` (`--color-accent`)
- **Transparent**: `#0000` (`--color-transparent`)
- **Hover Overlay**: `#1d1d15c2` (`--color-hover-overlay`)

### Shadow Colors
- **Small Shadow**: `rgba(0, 0, 0, 0.3)` (`--shadow-sm`)
- **Medium Shadow**: `rgba(0, 0, 0, 0.4)` (`--shadow-md`)
- **Large Shadow**: `rgba(0, 0, 0, 0.5)` (`--shadow-lg`)
- **Extra Large Shadow**: `rgba(0, 0, 0, 0.6)` (`--shadow-xl`)

## 🔤 Fonts Used

### Primary Font
- **CursorGothic** (Custom font)
  - Format: WOFF2
  - Weight: 400 (Regular)
  - Source: `assets/CursorGothic_Regular-s.p.a361088d.woff2`

### Fallback Fonts
The project includes a comprehensive fallback font stack:
- `-apple-system` (macOS/iOS)
- `BlinkMacSystemFont` (macOS)
- `'Segoe UI'` (Windows)
- `'Roboto'` (Android)
- `'Oxygen'` (KDE)
- `'Ubuntu'` (Ubuntu)
- `'Cantarell'` (GNOME)
- `'Fira Sans'` (Firefox OS)
- `'Droid Sans'` (Android)
- `'Helvetica Neue'` (Legacy)
- `sans-serif` (Generic fallback)

### Font Sizes (CSS Variables)
- `--font-size-xs`: `.875rem` (14px)
- `--font-size-sm`: `.850rem` (13.6px)
- `--font-size-base`: `1rem` (16px)
- `--font-size-lg`: `1.375rem` (22px)
- `--font-size-xl`: `1.625rem` (26px)
- `--font-size-2xl`: `2.25rem` (36px)
- `--font-size-3xl`: `4.5rem` (72px)

## 🛠️ Technologies Used

- **HTML5**: Semantic markup
- **CSS3**: Modern CSS features including:
  - CSS Custom Properties (Variables)
  - CSS Grid Layout
  - Flexbox
  - CSS Color Functions (`color-mix`)
  - CSS Transitions
  - Responsive Design

## 📸 Screenshots

### Desktop View
![Desktop View](assets/readme.png)


## 🎯 CSS Architecture

The project uses a well-organized CSS architecture:

### CSS Variables System
All colors, spacing, typography, and other design tokens are defined as CSS variables in `main.css`, making it easy to:
- Change themes
- Maintain consistency
- Update design system values

### Component-Based Styling
Styles are organized by component in `style.css`:
- Header/Navigation
- Hero sections
- Feature cards
- Testimonials
- Footer





