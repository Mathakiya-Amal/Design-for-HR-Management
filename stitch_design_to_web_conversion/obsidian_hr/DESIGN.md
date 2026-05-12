---
name: Obsidian HR
colors:
  surface: '#131315'
  surface-dim: '#131315'
  surface-bright: '#39393b'
  surface-container-lowest: '#0e0e10'
  surface-container-low: '#1c1b1d'
  surface-container: '#201f22'
  surface-container-high: '#2a2a2c'
  surface-container-highest: '#353437'
  on-surface: '#e5e1e4'
  on-surface-variant: '#cfc2d6'
  inverse-surface: '#e5e1e4'
  inverse-on-surface: '#313032'
  outline: '#988d9f'
  outline-variant: '#4d4354'
  surface-tint: '#ddb7ff'
  primary: '#ddb7ff'
  on-primary: '#490080'
  primary-container: '#b76dff'
  on-primary-container: '#400071'
  inverse-primary: '#842bd2'
  secondary: '#c8c6c5'
  on-secondary: '#303030'
  secondary-container: '#474746'
  on-secondary-container: '#b7b5b4'
  tertiary: '#b9c7e0'
  on-tertiary: '#233144'
  tertiary-container: '#8392a9'
  on-tertiary-container: '#1c2a3d'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#f0dbff'
  primary-fixed-dim: '#ddb7ff'
  on-primary-fixed: '#2c0051'
  on-primary-fixed-variant: '#6900b3'
  secondary-fixed: '#e5e2e1'
  secondary-fixed-dim: '#c8c6c5'
  on-secondary-fixed: '#1b1b1c'
  on-secondary-fixed-variant: '#474746'
  tertiary-fixed: '#d5e3fd'
  tertiary-fixed-dim: '#b9c7e0'
  on-tertiary-fixed: '#0d1c2f'
  on-tertiary-fixed-variant: '#3a485c'
  background: '#131315'
  on-background: '#e5e1e4'
  surface-variant: '#353437'
typography:
  display-lg:
    fontFamily: Manrope
    fontSize: 32px
    fontWeight: '700'
    lineHeight: '1.2'
    letterSpacing: -0.02em
  headline-md:
    fontFamily: Manrope
    fontSize: 24px
    fontWeight: '600'
    lineHeight: '1.3'
  title-sm:
    fontFamily: Manrope
    fontSize: 18px
    fontWeight: '600'
    lineHeight: '1.4'
  body-base:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.6'
  body-sm:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '400'
    lineHeight: '1.5'
  label-mono:
    fontFamily: Geist
    fontSize: 12px
    fontWeight: '500'
    lineHeight: '1.2'
    letterSpacing: 0.05em
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  container-max: 1440px
  gutter: 1.5rem
  margin-mobile: 1rem
  stack-sm: 0.5rem
  stack-md: 1rem
  stack-lg: 2rem
---

## Brand & Style

The brand identity for this design system is rooted in **Corporate Minimalism** with a high-performance edge. Designed for HR professionals and employees, the aesthetic prioritizes speed of comprehension and emotional stability. The dark theme is not merely a stylistic choice but a functional one, reducing eye strain for administrators managing dense payroll data and complex attendance tables.

The UI evokes a sense of "quiet authority"—it is unobtrusive, reliable, and modern. By utilizing a "Deep Black" canvas, the interface allows primary actions and critical status indicators to emerge with high visibility. The visual narrative moves away from traditional "office blue" toward a vibrant purple, suggesting a forward-thinking, technology-first approach to human resource management.

## Colors

This design system utilizes a high-contrast dark palette designed for clarity and depth. 

- **Primary Canvas:** The base layer is `#09090B` (Zinc-950), providing a true-dark foundation. 
- **Surface Layers:** Cards and containers use `#18181B` or `#27272A` to create a subtle sense of elevation through tonal shifts rather than heavy shadows.
- **Brand Action:** A vibrant purple (`#A855F7`) is reserved for primary calls-to-action (Sign In, Save, New Employee) and active navigation states.
- **Semantic Feedback:** 
    - **Present:** A vivid Emerald green for active status.
    - **Absent:** A bold Rose/Red for missing records.
    - **Leave:** A warm Orange for scheduled time-off.
- **Typography:** Primary text is set in `#FAFAFA` (Zinc-50) for maximum legibility against the dark background, with secondary metadata in `#A1A1AA` (Zinc-400).

## Typography

The typography system is a hybrid of **Manrope** for structural headings and **Inter** for data-heavy body content. 

- **Headings:** Manrope provides a refined, modern geometric feel that adds personality to page titles and profile names.
- **Interface & Data:** Inter is used for its exceptional readability in tabular views and forms. Its neutral character ensures that dense payroll information remains legible at small sizes.
- **Technical Labels:** The Geist font is used for monospaced elements, such as generated Login IDs (e.g., OIJODO20220001) and currency values in salary components, emphasizing precision and a technical aesthetic.

## Layout & Spacing

This design system employs a **12-column fluid grid** with fixed gutters to ensure consistent alignment of HR data. 

- **Directory Layout:** On desktop, the employee directory uses a responsive grid of cards (4 columns). On mobile, this reflows to a single-column list.
- **Tabular View:** Attendance and Payroll screens utilize a full-width layout to accommodate horizontally extensive tables. Column widths are fixed for "Date" and "Status" while "Employee Name" remains flexible.
- **Rhythm:** An 8px (0.5rem) base unit governs all spacing. Containers use 24px (1.5rem) internal padding to maintain a breathable feel within the dark theme.
- **Navigation:** A horizontal top bar houses the main modules (Employees, Attendance, Time Off), while secondary actions (Search, Filter) are placed in a sub-header bar directly above the content area.

## Elevation & Depth

To maintain a "sleek" dark theme, depth is communicated through **Tonal Layering** and **Subtle Borders** rather than traditional drop shadows.

- **Level 0 (Background):** Deepest black (`#09090B`).
- **Level 1 (Cards/Tables):** Slightly lighter gray (`#18181B`) with a 1px border of `#27272A`.
- **Level 2 (Modals/Dropdowns):** Medium gray (`#27272A`) with a fine `#3F3F46` border to separate the element from the background.
- **Glassmorphism:** Navigation bars and sticky headers should use a 12px backdrop blur with 80% opacity to provide context of the content scrolling underneath without adding visual clutter.

## Shapes

The shape language is consistently **Rounded (Level 2)**. 

- **Main Elements:** Standard cards, input fields, and buttons feature a `0.5rem` (8px) radius. This softens the high-contrast color palette, making the professional environment feel more approachable.
- **Avatars:** Profile pictures in the directory and top bar use circular (fully rounded) clipping.
- **Status Pills:** Indicators for "Present" or "On Leave" use a `rounded-full` (pill) style to distinguish them from interactive buttons.
- **Interactive States:** On hover, clickable cards should subtly increase in brightness rather than changing shape.

## Components

- **Buttons:** 
  - Primary: Solid purple background with white text. 
  - Secondary: Ghost style with a thin light-gray border.
- **Input Fields:** Darker than the card surface with a thin gray border. Upon focus, the border transitions to the primary purple. Labels are always positioned above the input.
- **Employee Cards:** Features a centered avatar, bold name, and a small status dot in the top-right corner. The entire card is a clickable surface.
- **Data Tables:** Row-based with subtle divider lines. Hover states on rows use a light tint (`white` at 5% opacity). Header cells are slightly darker with uppercase monospaced labels.
- **Attendance Systray:** A compact, floating or anchored utility for "Check IN/OUT." It uses large, clear action buttons and displays a running timer for the current shift.
- **Salary Configuration:** Uses a "Split View" layout—labels and descriptions on the left, input and calculation results on the right—to manage the high density of payroll components.