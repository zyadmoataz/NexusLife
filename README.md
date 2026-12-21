# Nexus — social network UI (Next.js 15)

A Facebook-style social interface built while learning the Next.js 15 App Router: three-column feed with stories, posts and comments, friend requests and birthdays in the right rail, profile pages, and Clerk authentication.

**Status: front end only.** The routes and components are built; data is not wired to a database yet (the settings page is a stub, and Prisma is installed without a schema). It does not run against real user data.

## What's in it

- **Feed:** `src/app/page.tsx` composes `Stories`, `AddPost` and `Feed`.
- **Profile:** `src/app/profile/[id]/page.tsx` with `ProfileCard`, `UserInfoCard` and `UserMediaCard`.
- **Right rail:** `FriendRequests`, `Birthdays`, `Ad`.
- **Auth:** `src/middleware.ts` protects routes with Clerk; `src/app/sign-in` and `src/app/sign-up` use Clerk's components.
- **Shell:** `NavBar`, `LeftMenu`, `RightMenu` and a mobile drawer, responsive from phone to desktop.

## Stack

Next.js 15 (App Router) · React 19 · TypeScript · Tailwind CSS · Clerk · next-cloudinary · Prisma (installed, no schema yet)

## Run it locally

```bash
npm install
npm run dev
```

Add `NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY` and `CLERK_SECRET_KEY` to `.env.local`.
