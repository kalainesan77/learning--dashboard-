# LearnOS — Learning Dashboard

A production-ready student learning dashboard built with **Next.js 14**, **Framer Motion**, **Tailwind CSS**, and **Supabase**.

## Features

- **Bento grid layout** with staggered entrance animations
- **Collapsible sidebar** with Framer Motion `layoutId` nav highlight
- **365-day activity graph** (GitHub-style contribution heatmap)
- **Animated progress bars** — mount-triggered `0% → value` transitions
- **Spring hover** on all tiles with glow border effects
- **Shimmer skeleton loaders** for async data
- **Mobile bottom nav** for responsive layout
- **Dark navy/teal/green** design system via CSS variables
- **Syne + DM Sans** typography pairing

## Architecture

```
app/
  layout.tsx          Root layout with Syne + DM Sans via next/font/google
  globals.css         CSS variables, shimmer keyframes, noise texture utility
  page.tsx            Redirects → /dashboard
  dashboard/
    page.tsx          Server Component — parallel data fetching via Promise.all
    loading.tsx       Spinning ring loader for Suspense/route transitions

components/
  DashboardShell.tsx  Client — bento grid layout + sidebar + mobile nav
  sidebar/
    Sidebar.tsx       Collapsible (220px ↔ 64px) with animated labels
    MobileNav.tsx     Fixed bottom bar for mobile
  tiles/
    HeroTile.tsx      Greeting + streak + XP progress bar
    StatsTile.tsx     4 animated stat cards (hours/completed/streak/level)
    QuickActionsTile.tsx  4 action buttons with icon + description
    CourseCard.tsx    Dynamic icon + ambient glow + progress bar
    CourseGrid.tsx    2-col grid wrapping CourseCards
    CourseGridSkeleton.tsx  Shimmer placeholder for loading state
    ActivityTile.tsx  365-day heatmap with intensity classes
  ui/
    BentoTile.tsx     Base tile: spring hover, fade-up mount, glow border
    ProgressBar.tsx   Framer Motion 0→value animation on mount
    DynamicIcon.tsx   Renders any Lucide icon from a DB string name

lib/
  data.ts             getCourses(), getMockProfile(), getMockActivity()
  supabase/
    server.ts         @supabase/ssr cookie-based server client
    client.ts         Browser client for client components

types/index.ts        Course, StudentProfile, ActivityDay interfaces
supabase/seed.sql     Table creation + 4 seed courses
```

## Deploy to Vercel

### 1. Clone & install
```bash
git clone <your-repo>
cd learning-dashboard
npm install
```

### 2. Set up Supabase (optional — works with mock data without it)
1. Create a project at [supabase.com](https://supabase.com)
2. Run `supabase/seed.sql` in the SQL editor
3. Copy your project URL and anon key

### 3. Environment variables
```bash
cp .env.example .env.local
# Fill in NEXT_PUBLIC_SUPABASE_URL and NEXT_PUBLIC_SUPABASE_ANON_KEY
```

### 4. Deploy
Push to GitHub, import in Vercel, add the env vars in Vercel's dashboard.

> **Note:** The dashboard works fully with mock data — Supabase is only needed if you wire up `getCourses()` in `lib/data.ts` to use the Supabase client.

## Local Development
```bash
npm run dev
# Open http://localhost:3000
```

## Customization

- **Colors**: Edit CSS variables in `app/globals.css` `:root`
- **Profile**: Edit `getMockProfile()` in `lib/data.ts`
- **Courses**: Edit the array in `getCourses()` or point to Supabase
- **Nav items**: Edit the `navItems` array in `components/sidebar/Sidebar.tsx`
