# TapCat - Binance-Style Bilingual Tap-to-Earn Web App

## Overview
TapCat is a premium tap-to-earn web platform with a Binance-inspired design (dark theme + yellow accents). Users tap a main button featuring a custom cat mascot with a glowing circle badge to earn small rewards. The platform includes subscription packages, daily/weekly tasks, boosters, referral system, wallet, and cryptocurrency payments via NOWPayments.

## Key Features
- **Bilingual Support**: Full Arabic (RTL) and English (LTR) with language toggle
- **Tap-to-Earn Mechanics**: Energy-based tap system with milestones and rewards
- **Cat Mascot**: Premium cat character in business attire with glowing yellow circle badge
- **Packages/Subscriptions**: Starter (Free), Pro ($9.99), Elite ($24.99) tiers with different multipliers and limits
- **Daily/Weekly Tasks**: Trackable tasks with claimable rewards
- **Boosters**: Turbo tap, energy refill, and multiplier boosters
- **Referral System**: Unique referral codes and bonus earnings
- **Wallet**: Balance tracking and transaction history
- **Crypto Payments**: BNB (BSC) payments via NOWPayments integration

## Tech Stack
- **Frontend**: React + TypeScript + Vite
- **Styling**: Tailwind CSS with Shadcn UI components
- **State**: TanStack React Query + Context API
- **Routing**: Wouter
- **Animation**: Framer Motion
- **Backend**: Express.js with in-memory storage
- **Languages**: Full i18n support for English and Arabic
- **Payments**: NOWPayments API for BNB (BSC) cryptocurrency payments

## Project Structure
```
├── client/
│   ├── src/
│   │   ├── components/      # Reusable UI components
│   │   │   ├── TapButton.tsx     # Main tap button with mascot
│   │   │   ├── EnergyBar.tsx     # Energy progress bar
│   │   │   ├── Header.tsx        # App header with language/theme toggle
│   │   │   ├── BottomNav.tsx     # Mobile bottom navigation
│   │   │   ├── StatsCard.tsx     # User stats display
│   │   │   ├── TaskCard.tsx      # Task item component
│   │   │   ├── PackageCard.tsx   # Subscription package card
│   │   │   └── BoosterCard.tsx   # Booster item component
│   │   ├── contexts/        # React contexts
│   │   │   ├── LanguageContext.tsx  # Bilingual support
│   │   │   ├── ThemeContext.tsx     # Dark/light mode
│   │   │   └── UserContext.tsx      # User state and tap logic
│   │   ├── pages/           # Route pages
│   │   │   ├── Dashboard.tsx    # Main tap screen
│   │   │   ├── Tasks.tsx        # Daily/weekly tasks
│   │   │   ├── Boosters.tsx     # Booster inventory
│   │   │   ├── Packages.tsx     # Subscription plans
│   │   │   ├── Checkout.tsx     # BNB payment checkout
│   │   │   ├── Referrals.tsx    # Referral program
│   │   │   └── Wallet.tsx       # Balance and history
│   │   ├── lib/             # Utilities
│   │   │   ├── i18n.ts          # Translations
│   │   │   └── queryClient.ts   # API client
│   │   └── App.tsx          # Main app with routing
├── server/
│   ├── routes.ts            # API endpoints
│   ├── storage.ts           # In-memory data storage
│   └── nowpayments.ts       # NOWPayments API integration
└── shared/
    └── schema.ts            # Data models and types
```

## API Endpoints

### Core Endpoints
- `GET /api/user` - Get current user data
- `PATCH /api/user` - Update user settings
- `POST /api/tap` - Process tap action
- `GET /api/packages` - List subscription packages
- `POST /api/packages/:id/subscribe` - Subscribe to free package
- `GET /api/tasks` - List all tasks
- `GET /api/user/tasks` - Get user task progress
- `POST /api/tasks/:id/claim` - Claim task reward
- `GET /api/boosters` - List all boosters
- `GET /api/user/boosters` - Get user booster inventory
- `POST /api/boosters/:id/activate` - Activate booster
- `GET /api/referrals` - Get referral stats
- `GET /api/history` - Get tap history

### Payment Endpoints (NOWPayments)
- `POST /api/payments/create` - Create BNB payment for package
  - Body: `{ packageId: string }`
  - Response: `{ payment, paymentDetails: { paymentId, payAddress, payAmount, payCurrency, priceAmount, priceCurrency, status } }`
- `GET /api/payments/:paymentId/status` - Get payment status from NOWPayments
- `GET /api/payments` - Get user's payment history
- `GET /api/payments/estimate?amount=X` - Get estimated BNB for USD amount
- `GET /api/payments/currencies` - Get available currencies
- `POST /api/nowpayments/ipn` - IPN webhook for payment confirmation (internal)

## Payment Flow
1. User clicks Subscribe on Pro/Elite package
2. Redirected to `/checkout?planId=pkg-X`
3. Frontend calls `POST /api/payments/create`
4. Payment details displayed (BNB amount, BSC address, QR code)
5. User sends exact BNB amount to the BSC address
6. Status polls every 10 seconds
7. NOWPayments sends IPN callback when payment confirmed
8. Package automatically activated on `finished`/`confirmed` status

## Environment Variables (Secrets)
- `NOWPAYMENTS_API_KEY` - NOWPayments API key for creating payments
- `NOWPAYMENTS_IPN_SECRET` - Secret for verifying IPN webhook signatures
- `NOWPAYMENTS_PUBLIC_KEY` - NOWPayments public key (optional)
- `SESSION_SECRET` - Session encryption secret
- `DATABASE_URL` - PostgreSQL connection string (created but not yet migrated)

## Design System
- **Primary Color**: Binance Yellow (#F0B90B / hsl 45 95% 50%)
- **Background**: Deep charcoal (dark mode default)
- **Typography**: Inter + Noto Sans Arabic
- **Border Radius**: Small (0.375rem / rounded-md)
- **Animations**: Subtle pulse, scale, and fade effects

## User Preferences
- Dark mode enabled by default (Binance-style)
- Language preference saved to localStorage
- Energy regenerates at 1 point per second

## Running the App
The app runs on `npm run dev` which starts both the Express backend and Vite frontend dev server on port 5000.

## Package Tiers
| Package | Price | Tap Multiplier | Daily Limit | Energy Regen | Max Energy |
|---------|-------|----------------|-------------|--------------|------------|
| Starter | Free  | 1x             | 10,000      | 1x           | 1,000      |
| Pro     | $9.99 | 1.5x           | 30,000      | 1.5x         | 2,000      |
| Elite   | $24.99| 2x             | 50,000      | 2x           | 5,000      |
