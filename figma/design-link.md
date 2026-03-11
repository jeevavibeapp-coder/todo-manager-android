# 🎨 Figma Design — TaskFlow Android

## Design System

### Color Tokens
| Token | Hex | Usage |
|---|---|---|
| `--bg` | `#0e0e0e` | App background |
| `--surface` | `#171717` | Input / card background |
| `--card` | `#1e1e1e` | Task card |
| `--border` | `#2a2a2a` | Borders, dividers |
| `--accent` | `#f0a500` | Primary amber accent |
| `--accent2` | `#e06c4a` | Gradient end, secondary |
| `--text` | `#f0ece4` | Primary text |
| `--muted` | `#6b6b6b` | Secondary / placeholder text |

### Typography
| Role | Font | Weight | Size |
|---|---|---|---|
| App title | Playfair Display | 700 | 36px |
| Section heading | Playfair Display | 600 | 22px |
| Body / task title | DM Sans | 500 | 15px |
| Labels / meta | DM Sans | 300-400 | 11-13px |

### Component Inventory
- **TaskCard** — card with check button, title, tag pill, timestamp, delete icon
- **FilterPill** — scrollable horizontal tag filter bar
- **StatPill** — total / done / pending counters
- **ProgressBar** — linear gradient fill with % label
- **FAB** — floating action button, 58×58dp, 18dp radius
- **BottomSheet Modal** — add task form, spring animation
- **Toast** — 2s notification, pill shape
- **n8n Dot** — 7px status indicator (grey/green/red)

### Screen Flows
1. **Home Screen** → header + stats + progress + filters + task list
2. **Add Task** → FAB tap → bottom sheet modal slides up
3. **Task Interaction** → tap check → toggle done state → auto sync
4. **n8n Sync** → tap sync button → webhook POST → dot flashes green

## How to recreate in Figma
1. Create a new file: `1 × 390×844px` frame (iPhone 14 sized)
2. Set background fill: `#0e0e0e`
3. Import fonts: Playfair Display + DM Sans from Google Fonts plugin
4. Build components in the Component page using the tokens above
5. Use Auto Layout for TaskCard and FilterPill
6. Export component specs with Dev Mode → link to `index.html`

## Code Connect (Android XML)
Components are mapped to `assets/index.html` via inline CSS classes:
- `.task-card` → TaskCard component
- `.filter-btn` → FilterPill component  
- `.fab` → FAB component
- `.modal` → BottomSheet component
