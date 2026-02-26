# ViktorForce App — Implementation Plan

## Overview

ViktorForce is a brand loyalty footwear app built as a **React web app** (mobile-first, responsive). It features a rewards system, shoe catalog, body-map apparel selector, and 3D product viewer.

---

## Visual Identity

### Color Palette
| Role | Color | Hex |
|------|-------|-----|
| Primary (dark navy) | █████ | `#1B3A5C` |
| Accent (orange) | █████ | `#E8852A` |
| Background (deep dark) | █████ | `#0F1923` |
| Card surface | █████ | `#162A3E` |
| Text primary | █████ | `#FFFFFF` |
| Text secondary | █████ | `#8FA4B8` |
| Success / earned | █████ | `#2ECC71` |
| Border / divider | █████ | `#1E3D5A` |

### Typography
- **Display / Headers**: Bold condensed athletic font (e.g. Oswald, Bebas Neue, or Barlow Condensed)
- **Body**: Clean sans-serif (e.g. Barlow, Source Sans 3)
- **Numbers / Points**: Tabular mono-weight for alignment in rewards

### Design Principles
- Dark, immersive feel — think Nike SNKRS meets a sports dashboard
- Cards with subtle depth (soft box-shadows, slight border glow on hover)
- Orange used sparingly as accent: CTAs, active states, badges, earned indicators
- Navy blue badge pills for point values (matching the rewards reference screenshot)
- Rounded corners on cards and badges (8–12px)
- Bottom tab navigation (mobile-first)

---

## Screen Specifications

### Screen 1: Rewards Screen (Priority 1)

**Purpose**: Show the user their loyalty status, points balance, and ways to earn.

**Layout (top to bottom):**
1. **Header bar** — "Rewards" title, user avatar/icon top-right
2. **Points balance card** — Large centered number showing total points, with a subtitle like "ViktorForce Points". Include a star/badge graphic (half-filled star from wireframe = tier progress). Show equivalent dollar value (e.g. "-$30 available")
3. **Tier progress bar** — Visual indicator of progress toward next tier (Bronze → Silver → Gold → Platinum)
4. **"Ways to Earn" section** — Structured list matching the reference screenshot:
   - Each row: navy blue badge pill (icon + point value) | description text
   - Rows:
     - 🏃 1 pt — per $1 spent
     - 🎮 100 pts — for product review after purchase
     - 🎥 250 pts — for gameday highlights
     - 🎂 200 pts — Birthday Bonus
     - 👤 300 pts — Referral Bonus
5. **Recent activity / transaction history** — Scrollable list of point earnings and redemptions
6. **Bottom nav bar** — Shared across all screens

**Component breakdown:**
- `RewardsScreen` (page container)
- `PointsBalanceCard` (hero card with star graphic + balance)
- `TierProgressBar` (segmented progress indicator)
- `EarnMethodList` → `EarnMethodRow` (badge pill + description)
- `TransactionList` → `TransactionRow` (date, description, +/- points)

---

### Screen 2: Shoes Grid (Priority 2)

**Purpose**: Browse the shoe catalog in a grid layout.

**Layout:**
1. **Header bar** — "Shoes" title, search icon, filter icon
2. **Filter/sort bar** — Horizontal scrollable chips (All, Running, Lifestyle, Basketball, New Arrivals, Sale)
3. **Product grid** — 3-column grid on mobile (matching wireframe's dense grid). Each cell:
   - Product thumbnail image (square, rounded corners)
   - Product name (truncated)
   - Price
   - Optional: "New" or "Sale" badge in orange
4. **Bottom nav bar**

**Component breakdown:**
- `ShoesScreen` (page container)
- `FilterChips` (horizontal scroll row)
- `ProductGrid` → `ProductCard` (image, name, price, badge)
- Tap on card → navigates to product detail or 3D selector

---

### Screen 3: Apparel Selector — Body Map (Priority 3)

**Purpose**: Tap on body zones to browse apparel by category. Interactive and visual.

**Layout:**
1. **Header bar** — no title needed, or "Shop by Category"
2. **Body map area** — Center of screen. Stylized human figure (SVG or positioned elements). Tappable zones with hover/tap highlights:
   - **Head** → Hats, headbands
   - **Torso** → Jerseys, hoodies, tees
   - **Arms** → Arm sleeves, wristbands
   - **Legs** → Shorts, joggers, leggings
   - **Feet** → Links to Shoes screen
   - Each zone has a small square indicator (from wireframe) that pulses or glows
3. **"Apparel Selector" label** at bottom of the body map card
4. **Bottom nav bar**

**Component breakdown:**
- `ApparelSelectorScreen`
- `BodyMap` (SVG-based interactive figure)
- `BodyZone` (clickable region with tooltip/label)
- Tapping a zone → navigates to a filtered product grid for that category

**Implementation approach:**
- SVG figure with `<path>` elements per zone
- CSS hover states: zone highlights with orange glow
- On tap: orange fill + navigate to category

---

### Screen 4: 3D Product Selector (Priority 4)

**Purpose**: Rotate and inspect a product in 3D before purchasing.

**Layout:**
1. **Header bar** — Product name or back arrow
2. **3D viewer area** — Large rounded container holding the 3D model. User can drag to rotate or use left/right arrow buttons below the viewer
3. **Arrow controls** — Left (←) and Right (→) buttons below the 3D viewport
4. **Product info** — Below the viewer: name, price, color selector, "Add to Cart" CTA (orange button)
5. **Bottom nav bar**

**Component breakdown:**
- `ProductDetailScreen`
- `ThreeDViewer` (Three.js or React Three Fiber canvas)
- `RotationControls` (arrow buttons + drag handler)
- `ProductInfo` (name, price, color swatches)
- `AddToCartButton`

**Implementation approach:**
- Use React Three Fiber (`@react-three/fiber`) + `@react-three/drei` for orbit controls
- Load `.glb` or `.gltf` shoe models
- Fallback: CSS 3D transforms on multiple product images if no 3D model available
- Left/right arrows rotate model by 45° increments with smooth tween

---

## Shared Components

| Component | Description |
|-----------|-------------|
| `BottomNavBar` | 4 tabs: Rewards, Shoes, Apparel, Profile. Active tab in orange. |
| `HeaderBar` | Screen title + optional right-side icons |
| `BadgePill` | Navy blue rounded pill with icon + number (used in rewards) |
| `ProductCard` | Reusable across Shoes grid and category grids |
| `AppShell` | Layout wrapper with nav + header + content area |

---

## Navigation Structure

```
App
├── /rewards          → RewardsScreen
├── /shoes            → ShoesScreen
│   └── /shoes/:id    → ProductDetailScreen (3D Selector)
├── /apparel          → ApparelSelectorScreen
│   └── /apparel/:cat → Filtered product grid
└── /profile          → (future)
```

**Router**: React Router v6
**Bottom nav**: Persistent across all top-level routes

---

## Data Models

### User
```
{
  id, name, email, avatar,
  pointsBalance: number,
  tier: "bronze" | "silver" | "gold" | "platinum",
  tierProgress: number (0-100),
  birthday: date
}
```

### Product
```
{
  id, name, price, images: string[],
  model3dUrl?: string,
  category: "shoes" | "hats" | "jerseys" | "shorts" | ...,
  tags: ["new", "sale", ...],
  rating: number
}
```

### Transaction
```
{
  id, date, description,
  points: number (positive = earned, negative = redeemed),
  type: "purchase" | "review" | "referral" | "birthday" | "redemption"
}
```

### EarnMethod
```
{
  icon: string,
  points: number | string,
  description: string
}
```

---

## Tech Stack

| Layer | Choice |
|-------|--------|
| Framework | React 18 + Vite |
| Routing | React Router v6 |
| Styling | Tailwind CSS |
| 3D rendering | React Three Fiber + Drei |
| Icons | Lucide React |
| State | React Context + useReducer (lightweight, no Redux needed) |
| Data | Mock JSON initially, API-ready structure |
| Fonts | Google Fonts (Oswald + Barlow) |

---

## Build Order for Claude Code

### Phase 1 — Foundation
1. Scaffold React + Vite + Tailwind project
2. Set up color palette as Tailwind config / CSS variables
3. Import fonts (Oswald, Barlow)
4. Build `AppShell`, `BottomNavBar`, `HeaderBar`
5. Set up React Router with 4 routes

### Phase 2 — Rewards Screen
6. Build `PointsBalanceCard` with star graphic and balance
7. Build `TierProgressBar`
8. Build `EarnMethodList` with navy badge pills (match reference screenshot exactly)
9. Build `TransactionList`
10. Assemble `RewardsScreen`

### Phase 3 — Shoes Grid
11. Build `ProductCard`
12. Build `FilterChips`
13. Build `ProductGrid`
14. Assemble `ShoesScreen`

### Phase 4 — Apparel Selector
15. Design SVG body figure
16. Build `BodyMap` with interactive zones
17. Wire zone taps to filtered grids
18. Assemble `ApparelSelectorScreen`

### Phase 5 — 3D Selector
19. Set up React Three Fiber
20. Build `ThreeDViewer` with orbit controls
21. Build `RotationControls` (arrow buttons)
22. Build product info + Add to Cart
23. Assemble `ProductDetailScreen`

---

## Notes for Claude Code

- Mobile-first: design for 390px width, scale up
- All mock data should live in `/src/data/` as JSON files for easy swapping to API later
- Use the rewards reference screenshot as the exact visual target for the earn methods list
- The star in the rewards wireframe is partially filled (bottom half orange) — this represents tier progress visually
- Body map should feel interactive and "alive" — subtle pulse animations on the zone indicators
- Bottom nav should use filled icons for active tab, outlined for inactive
- Orange is the CTA / accent color — never use it for backgrounds, only buttons, badges, active states, and highlights
