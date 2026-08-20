# Human Leverage AI™ — Design System Inventory
**Generated: 2026-08-20**
**Codebase: Emergent App Builder Project**
**Framework: Next.js 14.2.0 + Tailwind CSS 3.4.x**
**Status: READ-ONLY AUDIT — No code changes made**

> ⚠️ This is a REFERENCE repository only. It is NOT connected to the production app.

---

## 1. FULL COLOR PALETTE

### 1.1 Brand Core Colors
| Token | Hex | Usage |
|---|---|---|
| Brand Black | `#0a0a0a` | Page backgrounds |
| Brand Gold | `#FFD700` | Primary accent, CTAs, active states |
| Brand Pink | `#FF00A8` | Secondary accent, gradient endpoint |
| Brand White | `#ffffff` | Body text |

### 1.2 Brand Gradient
`linear-gradient(135deg, #FFD700 0%, #FF00A8 100%)`
Used on: CTA buttons, avatar circles, gradient text, progress bars

### 1.3 Background Variants
| Color | Value | Context |
|---|---|---|
| Glassmorphism base | `rgba(255,255,255,0.05)` | Cards, .glass utility |
| Glass hover | `rgba(255,255,255,0.08)` | .glass-hover:hover |
| Navbar | `bg-brand-black/80` | Sticky header |
| Sidebar | `bg-brand-black/50` | Fixed sidebar |
| Modal overlay | `bg-black/60` | Backdrop |
| Input | `bg-white/5` | Form inputs |

### 1.4 Text Opacity Tiers
| Class | Opacity | Usage |
|---|---|---|
| text-white | 100% | Headlines, primary text |
| text-white/80 | 80% | Secondary headings |
| text-white/70 | 70% | Pricing features, nav links |
| text-white/60 | 60% | Labels, inactive links |
| text-white/50 | 50% | Subtext |
| text-white/40 | 40% | Timestamps, metadata |
| text-white/30 | 30% | Placeholders, copyright |

### 1.5 Error / Success / Warning
| State | Text | Background | Border |
|---|---|---|---|
| Error | `text-red-400` | `bg-red-500/10` | `border-red-500/20` |
| Success | `text-green-400` | `bg-green-500/10` | `border-green-500/20` |
| Warning | `text-brand-gold` | `bg-brand-gold/10` | `border-brand-gold/20` |
| Usage critical >80% | — | `bg-red-500` | — |
| Usage moderate 50-80% | — | `bg-brand-gold` | — |
| Usage healthy <50% | — | `bg-green-400` | — |

### 1.6 Scrollbar Colors
| Element | Value |
|---|---|
| Track | `rgba(255,255,255,0.05)` |
| Thumb | `rgba(255,215,0,0.3)` |
| Thumb hover | `rgba(255,215,0,0.5)` |

---

## 2. TYPOGRAPHY

### Font Families
| Font | Usage |
|---|---|
| **Inter** | Primary body font (applied to body) |
| Playfair Display | Loaded but unused — available as CSS variable |

### Font Sizes
| Class | Size | Usage |
|---|---|---|
| text-xs | 12px | Timestamps, badges, validation errors |
| text-sm | 14px | Labels, nav links, button small, inputs |
| text-lg | 18px | Button large, sidebar brand, sub-headings |
| text-xl | 20px | Navbar brand, modal titles |
| text-2xl | 24px | Stat card values, usage tracker |
| text-3xl | 30px | Login headings desktop, pricing values |
| text-4xl | 36px | Dashboard hero greeting |
| text-5xl | 48px | Landing hero mobile |
| text-7xl | 72px | Landing hero desktop |

### Font Weights
| Class | Weight | Usage |
|---|---|---|
| font-normal | 400 | Body text |
| font-medium | 500 | Badges, progress % |
| font-semibold | 600 | Buttons, headings, nav |
| font-bold | 700 | Hero headings, stat values, logo |

---

## 3. SPACING SYSTEM

### Key Padding Values
- `py-3 / px-6` — buttons and inputs (most common)
- `p-6` — cards, modals
- `p-8` — page containers
- `py-20` — landing page sections

### Container Max-Widths
| Class | Size | Context |
|---|---|---|
| max-w-6xl | 1152px | Landing sections (primary) |
| max-w-5xl | 1024px | Content sections |
| max-w-md | 448px | Auth forms |
| Sidebar | 256px | Fixed sidebar width |

---

## 4. COMPONENT INVENTORY

### UI Primitives (components/ui/)
| Component | Variants |
|---|---|
| Button.tsx | primary, secondary, ghost · sm, md, lg · loading state |
| Card.tsx | hover=true, gradient=false |
| Input.tsx | label, error, icon |
| Modal.tsx | sm, md, lg sizes |

### Dashboard (components/dashboard/)
- **ProjectCard.tsx** — status badge, title, type, date
- **UsageStats.tsx** — interviews, builds, reset date

### Interview (components/interview/)
- **InterviewChat.tsx** — AI/user bubbles, bounce loading
- **ProgressBar.tsx** — gradient fill, question counter

### Layout (components/layout/)
- **Navbar.tsx** — search, notifications, avatar dropdown
- **Sidebar.tsx** — 6 nav links, active states, help card
- **Footer.tsx** — 4-column layout

### Subscription (components/subscription/)
- **PricingCard.tsx** — isPopular variant (scale-105 + gradient bg)
- **UsageTracker.tsx** — color-coded progress bar

### Custom CSS Classes (globals.css)
| Class | Purpose |
|---|---|
| `.glass` | bg rgba(255,255,255,0.05), backdrop-blur(12px) |
| `.glass-hover` | Gold border + lighter bg on hover |
| `.gradient-text` | Gold→Pink gradient text |
| `.gradient-border` | Gradient border via pseudo-element |
| `.btn-primary` | Gradient button, black text, hover lift |
| `.btn-secondary` | White/5 bg, gold border on hover |

---

## 5. ANIMATIONS & EFFECTS

### Custom Keyframe Animations
| Name | Class | Effect |
|---|---|---|
| Glow | `animate-glow` | Gold→Pink box-shadow pulse, 2s infinite |
| Float | `animate-float` | translateY(-20px) at 50%, 6s infinite |

### Tailwind Animations Used
- `animate-spin` — loading spinners
- `animate-bounce` — chat loading dots (3 dots, staggered 0/150/300ms)
- `animate-in fade-in zoom-in-95` — modal entrance

### Transitions
- `duration-300` — primary (buttons, cards, hover effects)
- `duration-200` — sidebar nav links
- `duration-500` — progress bar fills

### Glassmorphism Spec
| Property | Value |
|---|---|
| Background | `rgba(255,255,255,0.05)` |
| Backdrop blur | `blur(12px)` |
| Border | `1px solid rgba(255,255,255,0.1)` |
| Navbar/Sidebar blur | `backdrop-blur-xl` (24px) |

### Shadows
- Button hover glow: `0 10px 40px rgba(255,215,0,0.3)`
- Dropdown: `shadow-xl`

### Border Radius Scale
| Class | Value | Primary Use |
|---|---|---|
| rounded-lg | 0.5rem | Buttons, inputs (most common) |
| rounded-xl | 0.75rem | Stat cards, project cards |
| rounded-2xl | 1rem | Cards, modals, chat bubbles |
| rounded-full | 50% | Avatars, badges, progress bars |

---

## 6. ICONS (lucide-react v0.323.0)

Sparkles, LayoutDashboard, MessageSquare, FolderOpen, Download, CreditCard, Settings, Bell, Search, User, LogOut, X, Check, Clock, CheckCircle, Loader, Zap, Calendar, ArrowRight, ChevronDown, Star

Sizes: `w-4 h-4` (inline) · `w-5 h-5` (nav) · `w-7 h-7` (logo)

---

## 7. RESPONSIVE BREAKPOINTS

| Prefix | Width | Key Uses |
|---|---|---|
| md: | 768px | Grid changes, font scaling, show desktop nav |
| lg: | 1024px | Wider layout adjustments |

- Hero: `text-5xl → md:text-7xl`
- Grids: `grid-cols-1 → md:grid-cols-2 → md:grid-cols-3`