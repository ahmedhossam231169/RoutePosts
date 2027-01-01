# RoutePosts

A small social app: post, like and comment, follow people, and browse a feed of what they
post. React on Vite, talking to a REST API.

**Live:** https://route-posts-iota.vercel.app
**Demo login:** `ah7428839+demo@gmail.com` / `RouteDemo2026!`

## Stack

React 19 · TypeScript · Vite · Tailwind 4 · HeroUI + Gravity UI · axios ·
React Hook Form + Zod · react-router

## How it fits together

| Area | Where |
| --- | --- |
| HTTP | `src/services/` — one module per resource, all on one axios base URL |
| Session | `src/components/context/authcontext.tsx` — token in `localStorage`, sent as a bearer header |
| Guard | `src/lib/protactedRoutes/` — a signed-out visit lands on the sign-in screen |
| Forms | `src/lib/schema/` — Zod schemas, one for sign-in and one for registration |
| Screens | `src/pages/` — feed, community, sign in |

## The part that took the work

Keeping one session honest across two layers. The token in `localStorage` drives the axios
header, the route guard reads the same context, and the shell has to survive a reload
without flashing the sign-in screen on the way. Likes and comments update per post instead
of refetching the whole feed, so one tap doesn't re-render the page.

## Run it

```bash
npm install
npm run dev
```

This is the front end only; the API lives in a separate service. The base URL is set in the
service layer and points at the public demo API by default.
