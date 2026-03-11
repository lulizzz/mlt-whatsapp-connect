# CLAUDE.md - MLT WhatsApp Connect

## Project Overview

Next.js 15 application that wraps the UAZ WhatsApp API (`https://mltcorp.uazapi.com`) to provide QR-code-based WhatsApp Business connection management. Two interfaces: a simplified client flow (`/`) and a full admin dashboard (`/admin`). Portuguese-localized client UI.

## Tech Stack

- **Framework:** Next.js 15.5 with App Router, React 19, TypeScript 5
- **Styling:** Tailwind CSS v4 with CSS variables (OKLCh color space), Shadcn/UI components via CVA
- **Icons:** Lucide React
- **Package Manager:** pnpm
- **Build:** Turbopack (dev and build)
- **Deployment:** Vercel

## Project Structure

```
app/
├── layout.tsx                          # Root layout (Geist fonts)
├── page.tsx                            # Client interface (imports ClientWhatsAppConnect)
├── globals.css                         # Tailwind theme variables, dark mode
├── admin/page.tsx                      # Admin dashboard (imports WhatsAppConnect)
└── api/whatsapp/instances/
    ├── route.ts                        # POST: Create instance
    └── [token]/
        ├── route.ts                    # DELETE: Delete, POST: Disconnect
        ├── connect/route.ts            # POST: Generate QR/pairing code
        └── status/route.ts             # GET: Poll connection status
components/
├── client-whatsapp-connect.tsx         # Client step-by-step connection flow
├── whatsapp-connect.tsx                # Admin multi-instance dashboard
└── ui/                                 # Shadcn/UI primitives (card, button, badge, label, input)
lib/
├── whatsapp-api.ts                     # WhatsAppApiService class + TypeScript types
└── utils.ts                            # cn() classname helper
```

## Commands

```bash
pnpm dev          # Dev server with Turbopack
pnpm build        # Production build with Turbopack
pnpm start        # Start production server
pnpm lint         # ESLint (Next.js core-web-vitals + TypeScript rules)
```

## Environment Variables

```
WHATSAPP_ADMIN_TOKEN        # Required. UAZ API admin token (server-side)
NEXT_PUBLIC_WHATSAPP_ADMIN_TOKEN  # Same token exposed client-side (fallback)
NODE_TLS_REJECT_UNAUTHORIZED=0    # Dev only. API routes use rejectUnauthorized: false
```

## Architecture & Patterns

### API Layer
- All API routes are in `app/api/whatsapp/instances/` and proxy to the UAZ API
- Server-side routes use `admintoken` header for creation, `token` header for instance ops
- API routes use a custom HTTPS agent with `rejectUnauthorized: false` (dev convenience)
- Client-side calls go through `WhatsAppApiService` in `lib/whatsapp-api.ts`

### Key Types (lib/whatsapp-api.ts)
- `WhatsAppInstance` — instance state including token, status, qrcode, paircode
- `WhatsAppApiResponse` — API response with connected/loggedIn booleans, jid, instance
- Instance status is one of: `'disconnected' | 'connecting' | 'connected'`

### State Management
- React `useState`/`useEffect` only — no external state library
- All components are client components (`'use client'`)
- No persistent storage; state resets on page refresh

### Client Interface (/)
- Step-based flow: Initial → Created → QR Generated → Connected (or Error)
- Auto-polls status every 3 seconds when QR is displayed
- 30-second countdown timer between retry attempts
- Extracts phone number from JID format (`5511999999999@s.whatsapp.net`)

### Admin Interface (/admin)
- Multi-instance grid layout (2-3 columns responsive)
- Auto-refreshes connecting instances every 5 seconds
- Manual refresh, delete, disconnect per instance
- QR code display with optional phone pairing code

### UI Components
- Shadcn/UI components in `components/ui/` styled with CVA variants
- Button variants: default, destructive, outline, secondary, ghost, link
- Badge for status indicators (green=connected, yellow=connecting, gray=disconnected)

## Conventions

- Portuguese labels in client UI ("Criar Instância MLT", "Conectado", etc.)
- English in admin UI and code
- QR images rendered via `next/image` with base64 src from API
- Error handling: try-catch around all network calls, user-friendly messages displayed
- Console logging for debugging; no structured logging library
- Path alias: `@/*` maps to project root

## Common Gotchas

- The UAZ API SSL certificate may cause issues; server routes explicitly disable SSL verification
- `NEXT_PUBLIC_WHATSAPP_ADMIN_TOKEN` is exposed to the browser — this is intentional for the current architecture but should be addressed for production security
- No test suite exists; rely on `pnpm lint` and `pnpm build` for validation
- The `features-8.tsx` component in `components/ui/` is a standalone marketing section, not part of the core flow
