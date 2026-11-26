# StudioNest Frontend

<div align="center">

![Next.js](https://img.shields.io/badge/Next.js-16.4-black?logo=nextdotjs)
![React](https://img.shields.io/badge/React-19.3-149ECA?logo=react)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4-38B2AC?logo=tailwindcss)

**A responsive marketplace for discovering and booking creative production spaces.**

[Live Application](https://studio-nest-client.vercel.app/) · [Backend Repository](https://github.com/Nafiz-365/Studio-Nest-Server)

</div>

## Overview

StudioNest connects creatives with photo studios, film stages, podcast lounges,
music suites, and workshops. Guests can explore listings, request reservations,
download invoices, and save favorites. Hosts can publish listings and manage
incoming booking requests.

StudioNest is an application-style Next.js interface with server-rendered route
data, Better Auth sessions, and authenticated proxy calls to the companion
Express API. It does not process real payments.

## Highlights

- Search, filter, and sort studios by category, location, capacity, and budget
- Explore studio galleries, amenities, rates, host details, rules, and reviews
- Register or sign in with email/password or configured Google OAuth
- Request bookings and prevent unavailable time slots
- Review booking costs, fees, deposits, and generated PDF invoices
- Create and manage studio listings
- Accept or decline requests from the host dashboard
- Save studios to a wishlist and switch between light and dark themes
- Protect account routes at both the middleware and page layers

## Technology

| Area                      | Technology                                    |
| ------------------------- | --------------------------------------------- |
| Framework                 | Next.js 16.4 App Router                       |
| UI                        | React 19.3, Tailwind CSS 4, Base UI           |
| Language                  | TypeScript 5                                  |
| Authentication            | Better Auth with MongoDB and JWT plugin       |
| State                     | React Context with `localStorage` persistence |
| Media and animation       | Swiper, Framer Motion, Lucide React           |
| Notifications and reports | Sonner and jsPDF                              |

## Application Architecture

```text
src/
├── app/          App Router pages and API routes
│   └── api/      Better Auth and authenticated backend proxy routes
├── components/   Shared layout and reusable UI
├── data/         Categories and fallback seed data
├── lib/         Auth, application state, API helpers, and utilities
├── views/        Feature-level client UI
├── proxy.ts      Route protection for signed-out users
└── types.ts      Shared TypeScript domain models
```

The `AppProvider` in `src/lib/AppContext.tsx` owns theme, user state, studios,
bookings, host requests, and wishlist state. It hydrates browser persistence
from `studionest.*.v1` keys and gracefully falls back to seed data when the API
is unavailable.

Public studio pages fetch from the Express server through
`src/lib/server-api.ts`. Sensitive browser actions use the same-origin
`/api/backend/*` proxy, which verifies the Better Auth session and adds a
server-side JWT before forwarding the request to Express.

## Application Routes

| Route                               | Description                              |
| ----------------------------------- | ---------------------------------------- |
| `/`                                 | Featured studios and home experience     |
| `/studios`                          | Studio directory with search and filters |
| `/studios/[id]`                     | Studio details and reservation flow      |
| `/studios/edit/[id]`                | Protected listing editor                 |
| `/add-studio`                       | Protected listing creation               |
| `/dashboard`                        | Authenticated account overview           |
| `/my-listings`                      | Host studio management                   |
| `/host-bookings`                    | Incoming booking requests                |
| `/my-bookings`                      | User reservations and invoice actions    |
| `/wishlist`                         | Saved studio listings                    |
| `/profile`                          | Account profile                          |
| `/login`, `/register`               | Authentication                           |
| `/about`, `/how-it-works`, `/terms` | Informational pages                      |

## Getting Started

### Prerequisites

- Node.js 20 or newer
- npm
- MongoDB for Better Auth
- [StudioNest backend](https://github.com/Nafiz-365/Studio-Nest-Server) running locally

### Installation

From a PowerShell terminal:

```powershell
cd C:\Users\hp\Desktop\Studio-Nest-Client
npm install
Copy-Item .env.example .env.local
```

Configure `.env.local`:

```dotenv
NEXT_PUBLIC_API_BASE_URL=http://localhost:8000
NEXT_PUBLIC_APP_URL=http://localhost:3000
NEXT_PUBLIC_IMGBB_API_KEY=

BETTER_AUTH_SECRET=replace-with-a-long-random-secret
BETTER_AUTH_URL=http://localhost:3000
MONGODB_URI=mongodb+srv://username:password@cluster.mongodb.net/?retryWrites=true&w=majority
GOOGLE_CLIENT_ID=
GOOGLE_CLIENT_SECRET=
```

Start the backend first, then start the frontend:

```powershell
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

## Environment Variables

| Variable                    |  Required   | Description                                                          |
| --------------------------- | :---------: | -------------------------------------------------------------------- |
| `MONGODB_URI`               |     Yes     | MongoDB connection used by Better Auth                               |
| `BETTER_AUTH_SECRET`        |     Yes     | Production signing secret; use a long random value                   |
| `BETTER_AUTH_URL`           | Recommended | Canonical frontend origin used by Better Auth                        |
| `NEXT_PUBLIC_APP_URL`       | Recommended | Browser auth and application origin                                  |
| `NEXT_PUBLIC_API_BASE_URL`  | Recommended | Express API origin; defaults to `http://localhost:8000`              |
| `API_BASE_URL`              |     No      | Server-only proxy API origin; defaults to `NEXT_PUBLIC_API_BASE_URL` |
| `NEXT_PUBLIC_IMGBB_API_KEY` |     No      | Enables direct ImgBB image uploads                                   |
| `GOOGLE_CLIENT_ID`          |     No      | Google OAuth client ID                                               |
| `GOOGLE_CLIENT_SECRET`      |     No      | Google OAuth client secret                                           |

Set both Google variables and register the deployed callback origin to enable
Google sign-in. `NEXT_PUBLIC_*` variables are browser-visible and must not
contain private secrets.

## Available Commands

```powershell
npm run dev       # Start the Next.js development server
npx tsc --noEmit  # Verify TypeScript types
npm run lint      # Run ESLint
npm run build     # Create a production build
npm run start     # Serve a completed production build
```

This repository does not currently define an automated test script.

## Security and Deployment

- The same-origin backend proxy validates sessions and obtains a Better Auth JWT
- Protected routes also have client-side guards in `ProtectedRoute`
- Keep MongoDB, Better Auth, Google OAuth, and production API secrets outside Git
- Set `BETTER_AUTH_URL` and `NEXT_PUBLIC_APP_URL` to the deployed frontend origin
- Set `NEXT_PUBLIC_API_BASE_URL` and `API_BASE_URL` to the deployed Express origin
- The public `NEXT_PUBLIC_IMGBB_API_KEY` is suitable for browser uploads only
- Configure CORS and OAuth callback origins explicitly in production

## Related Repository

- Backend: [StudioNest Server](https://github.com/Nafiz-365/Studio-Nest-Server)

## License

This project is private unless a license is explicitly added by the repository
owner.
