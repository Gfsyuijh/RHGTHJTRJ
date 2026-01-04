# Design Guidelines: Binance-Style Tap-to-Earn Web App

## Design Approach
**Reference-Based**: Binance exchange platform + Telegram tap-to-earn games (Hamster Kombat style)
- Professional fintech aesthetic with gamified elements
- Premium dark interface with strategic accent highlights
- Balance between serious trading platform and engaging game mechanics

## Typography System
**Font Stack**: Inter or IBM Plex Sans via Google Fonts
- **Display**: 600 weight, 2.5rem-4rem for hero/main numbers
- **Headers**: 600 weight, 1.5rem-2rem for card titles
- **Body**: 400 weight, 1rem for descriptions
- **Numbers/Stats**: 700 weight, tabular-nums for counters
- **Arabic Support**: Ensure proper Arabic numerals (٠-٩) with Noto Sans Arabic fallback

## Layout System
**Spacing Units**: Tailwind 2, 4, 6, 8, 12, 16 units
- Mobile: p-4, gap-4 for cards
- Desktop: p-6 to p-8, gap-6 to gap-8
- Section padding: py-12 mobile, py-16 desktop

**Container Strategy**:
- Max-width: max-w-6xl for content
- Dashboard: Single column mobile, 2-3 column grid desktop
- RTL/LTR: Mirror all layouts using dir="rtl" attribute

## Core Component Library

### Main Tap Button (Hero Element)
- Massive circular button (280px-320px diameter desktop, 220px mobile)
- Cat mascot centered inside with glowing circle badge overlay
- Subtle pulse animation on idle state
- Press effect: scale(0.95) with haptic-style bounce
- Energy ring circling the button showing remaining energy
- Display tap counter directly below button in large numerals

### Dashboard Cards
- Dark panels with subtle border treatment
- Rounded corners (rounded-xl)
- Internal padding: p-6
- Hover: slight lift shadow (no color change)
- Card header: bold title + accent icon
- Card body: clean data presentation with progress bars

### Progress Bars
- Thin height (h-2)
- Rounded ends (rounded-full)
- Animated fill with smooth transitions
- Show percentage label when relevant
- Multi-segment bars for milestone progress

### Stats Display
- Large numbers with small labels beneath
- Grid layout: 2-3 stats per row
- Icon + number + label vertical stack
- Minimal decorative elements

### Package Cards (Pricing)
- Vertical cards with clear tier hierarchy
- Badge for "Most Popular"
- Feature list with checkmarks
- Price prominence at top
- CTA button at bottom (full-width)
- Comparison table view for desktop

### Task Lists
- Checkbox-style completion indicators
- Reward value aligned right
- Progress bar for multi-step tasks
- "Claim" button appears when completed
- Grouping: Daily vs. Weekly sections

### Navigation
- Bottom tab bar (mobile): 5 main sections
- Sidebar (desktop): persistent left rail
- Language toggle: Flag icons in top-right
- Notifications bell with badge counter

## Page-Specific Layouts

### Landing Page (Pre-Auth)
**Sections**:
1. **Hero**: Full viewport with animated cat mascot demonstration, headline emphasizing "Tap & Earn", quick stats (users, total rewards)
2. **How It Works**: 3-step visual guide with icons
3. **Features Grid**: 2x3 cards showcasing tasks, boosters, referrals
4. **Packages Preview**: Simplified pricing cards
5. **Social Proof**: User testimonials or earning stats
6. **Footer**: Minimal with links, language selector, legal

### Dashboard (Main App)
**Layout**:
- Hero Section: Tap button + energy bar + current balance
- Quick Stats: 3-4 metrics (today's taps, level, rank, energy)
- Active Boosters: Horizontal scrolling pills
- Daily Tasks: Compact list (top 3 visible)
- Recent Activity: Mini transaction log

### Tasks Page
- Tab navigation: Daily / Weekly / Completed
- Each task as full-width card
- Visual progress for multi-step tasks
- Claim buttons prominent when ready

### Packages Page
- Hero: "Upgrade Your Earning Power"
- Comparison table (desktop) showing all features
- Cards (mobile) with swipe navigation
- Current plan highlighted
- Clear feature differentiation per tier

## Animations & Interactions
**Minimal & Purposeful**:
- Tap button: bounce-back on press (200ms)
- Reward notification: slide-up toast (300ms ease-out)
- Energy refill: smooth linear fill animation
- Level up: celebratory modal with confetti (use canvas-confetti library)
- Card reveals: stagger-fade-up on scroll (100ms delay between)

## Images Strategy
**Hero Image**: Yes - Full viewport background showing abstract geometric patterns or subtle grid (not photo)
**Mascot**: Custom cat character illustration (SVG or high-res PNG) - centered in tap button
**Icons**: Heroicons for UI elements, custom mascot variations for achievements
**Package Cards**: Consider subtle background patterns or gradients (no photos)

## Bilingual Considerations
- All spacing identical in both languages
- Number formatting: Western (English) vs. Arabic numerals
- Text alignment: left (LTR) vs. right (RTL)
- Icon positions: mirror horizontally for RTL
- Maintain same visual weight in both scripts

## Mobile-First Priority
- Tap button occupies 50-60% of initial viewport
- Bottom navigation sticky and always visible
- Pull-to-refresh for dashboard updates
- Swipeable card stacks where applicable
- Touch targets minimum 44px

**Design Principle**: Professional credibility of Binance + playful engagement of tap-to-earn games. Every interaction should feel responsive, rewarding, and premium.