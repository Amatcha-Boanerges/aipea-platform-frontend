# architecture.md

## 1. Introduction

This document describes the software architecture of the **AIPEA Platform Frontend**: the public website and member portal for the **Africa Institute of Personal & Executive Assistants** (AIPEA), a professional membership and certification body based in Accra, Ghana. It is kept in sync with the codebase in `aipea-platform-frontend/` (Next.js 16.2.9, React 19.2.4, App Router).

It documents the code **as it exists today** (branch `develop`, 75 commits, last commit `27deb8e` "feat: align Pathfinder Audit with the spec and add result payload"). It is not a target design. Known gaps and risky decisions are tracked in **`setup/issues-log.md`** (IDs `ISS-001`…), summarised in **§10**.

**Related documents:**
* **`setup/issues-log.md`**: every open issue with severity, location and source, plus issues that have been resolved.
* **Root `ARCHITECTURE.md`**: an earlier audit, now merged into this file. Its unique content (the removed Firebase design and the new-developer orientation) lives in §5 and §13 here. Its outdated statements are listed in the issues log.
* **`AGENTS.md` / `CLAUDE.md`**: agent rules. This Next.js version has breaking changes; read `node_modules/next/dist/docs/` before writing framework code.
* **Content sources**: every fact in `src/lib/facts.ts` cites a client document (`[CI]`, `[ABT]`, `[DES]`, `[TF]`, `[DD]`, `[WHY]`, `[PRO]`, `[CS]`). The Track Finder follows the *AIPEA Pathfinder Audit System* spec.

**The site has two halves:**

| Half | Routes | Data |
|---|---|---|
| **Marketing site** (static content) | `/`, `/about`, `/membership`, `/certification`, `/events`, `/resources` | All copy lives in the repo (`src/lib/facts.ts` plus page-level copy). |
| **Member portal** (dynamic) | `/sign-up`, `/sign-in`, `/dashboard`, `/certification/track-finder`, `/checkout` (dormant) | Browser-local storage via `src/lib/localBackend.ts`. **No network backend.** |

**Tech Stack Summary:**
* **Frontend Framework**: Next.js 16.2.9 (App Router) with TypeScript 5 (`strict: true`, alias `@/*` → `src/*`). Scripts run webpack explicitly (`next dev --webpack`, `next build --webpack`), not Turbopack.
* **React Version**: React 19.2.4 / React DOM 19.2.4
* **Rendering model**: Every page is a **Client Component** (`'use client'`). Only `app/layout.tsx` is a Server Component. Pages prerender as static shells and hydrate fully on the client.
* **Styling/UI**: **Inline `style={{}}` objects** driven by design tokens in `src/components/site/tokens.ts`, plus `src/app/globals.css` for media queries, keyframes and resets. Tailwind CSS 4 is installed (`@import "tailwindcss"`, `@theme` tokens) but live pages barely use utility classes.
* **Animation**: Framer Motion 12, wrapped in a global `MotionConfig reducedMotion="user"` (`src/app/providers.tsx`).
* **Icons**: Lucide React
* **Theming**: `next-themes` `ThemeProvider` is mounted, but the site is light-only in practice.
* **Fonts**: `next/font/google`, DM Sans loaded twice and exposed as `--font-syne` (display) and `--font-inter` (body). Both are DM Sans despite the variable names.
* **Content**: TypeScript constants in `src/lib/facts.ts` (single source of truth for published facts) and `src/lib/trackFinder.ts` (audit questions, scoring and result copy). No CMS, no Markdown/MDX.
* **Forms**: Hand-rolled `useState` + `if` validation. `zod` is listed in `devDependencies` but **not imported anywhere**.
* **Auth & Data**: ⚠️ **Disconnected from any backend.** `src/lib/localBackend.ts` stores accounts, the session, member profiles and saved audits in `localStorage` (demo only: plaintext passwords, nothing shared between devices). Firebase Auth and Firestore were removed in `fdc4668`. The public API of `src/lib/auth.ts` and `src/hooks/useAuth.ts` was preserved so a real backend can be reconnected behind them.
* **Google sign-in**: The button is rendered, but `continueWithGoogle()` always throws `auth/operation-not-allowed`, which shows "Google sign-in isn't available right now".
* **Payments**: Paystack inline script loaded from `src/app/checkout/page.tsx`. ⚠️ **Dormant**: nothing links to `/checkout`, and no payment is verified.
* **Email**: None. No transactional or marketing email is sent from this repo.
* **API routes / server actions / middleware**: None.
* **Analytics / monitoring**: None.
* **Testing**: None (no test runner, no test files).
* **Lint**: ESLint 9 flat config with `eslint-config-next` (core-web-vitals + typescript).
* **Deployment**: ✅ **Vercel**, via GitHub Actions `.github/workflows/deploy.yml` on push to `main` (`npm ci` → `npx vercel --prod --yes`). Metadata base URL: **https://www.aipea.co**.


## 2. Folder & File Structure

```
aipea-platform-frontend/
├── .github/
│   └── workflows/
│       └── deploy.yml           # On push to main: npm ci → npx vercel --prod (no lint/typecheck/build gate)
├── .gitignore                   # Ignores node_modules, .next, .env* (except .env.example), .vercel, next-env.d.ts
├── AGENTS.md                    # Agent rules: "This is NOT the Next.js you know" — read node_modules/next/dist/docs/
├── CLAUDE.md                    # Just "@AGENTS.md"
├── ARCHITECTURE.md              # Earlier architecture audit (partly stale — see §1)
├── README.md                    # ⚠️ Still the default create-next-app README
├── eslint.config.mjs            # ESLint 9 flat config: next/core-web-vitals + next/typescript
├── next.config.ts               # Empty config object ({})
├── next-env.d.ts                # Generated Next types (gitignored)
├── package.json                 # Scripts: dev / build (both --webpack), start, lint
├── postcss.config.mjs           # @tailwindcss/postcss
├── tsconfig.json                # strict, moduleResolution bundler, @/* → ./src/*
├── setup/
│   └── architecture.md          # This file
├── public/                      # Static assets, served as-is
│   ├── docs/
│   │   └── aipea-2026-prospectus.pdf   # Track Finder "Download prospectus" (PROSPECTUS_URL)
│   ├── images/
│   │   └── conference/
│   │       └── optimized/       # ~36 photos (.webp / .jpg): page heroes, auth slides, homepage, leadership
│   ├── logo/
│   │   ├── icon.png             # The only logo in use (Logo.tsx)
│   │   └── AIPEA6.png · aipea-mark.png · aipea-horizontal.png   # ⚠️ Unused
│   └── auth-side.jpg · file.svg · globe.svg · next.svg · vercel.svg · window.svg   # ⚠️ Unused (create-next-app leftovers / old auth image)
└── src/
    ├── app/                     # Next.js App Router
    │   ├── layout.tsx           # Root layout (Server Component): fonts, metadata, extension-attr cleanup script, <Providers>
    │   ├── providers.tsx        # ThemeProvider (next-themes) + MotionConfig reducedMotion="user"
    │   ├── globals.css          # Tailwind import, @theme tokens, .aipea scoped reset, ~87 aipea-* responsive hook classes
    │   ├── icon.png             # Favicon (App Router file convention)
    │   ├── page.tsx             # "/" → renders <AIPEA />
    │   ├── about/page.tsx       # Story, Core Statements, DNA values, stakeholder statements, leadership, governance, contact (#contact)
    │   ├── membership/page.tsx  # Why join, tiers + benefits table (PricingBreakdown)
    │   ├── certification/
    │   │   ├── page.tsx         # Credential, 3 strands × 2 tracks (#strands), assessment stage flow
    │   │   └── track-finder/
    │   │       └── page.tsx     # Pathfinder Audit: 5 scored questions → teaser → sign in, or bio → organisation (creates account) → result + save
    │   ├── events/page.tsx      # AIPEA Conference 2027, past PA Conferences (2019–2026), meetups/webinars "coming soon"
    │   ├── resources/page.tsx   # Templates/tools "coming soon"
    │   ├── sign-in/page.tsx     # Email/password sign-in (?next= aware), Google button (always unavailable)
    │   ├── sign-up/page.tsx     # Free Associate sign-up (?next= aware), newsletter consent checkbox
    │   ├── dashboard/page.tsx   # Member dashboard (client-side auth gate): profile, credential card, stats, Track Finder prompt, roadmap
    │   └── checkout/page.tsx    # ⚠️ Dormant Paystack checkout — nothing links here
    ├── components/
    │   ├── AIPEA.tsx            # The whole homepage (604 lines): Hero, PillarStrip, About, CoreValues, EventHighlight, Contact
    │   ├── site/                # Shared site chrome and page kit
    │   │   ├── tokens.ts        # C (palette), EASE, dis/bod (font stacks), INNER, SECTION
    │   │   ├── PageKit.tsx      # PageShell, PageHero, SectionHeading, FeatureGrid, SplitFeature, StatBand, CTASection, PricingBreakdown
    │   │   ├── SiteNav.tsx      # Fixed top nav; NAV array drives desktop bar + mobile drawer
    │   │   ├── SiteFooter.tsx   # Footer columns, LinkedIn, contact details from facts.ts
    │   │   ├── Reveal.tsx       # Scroll-in fade/slide wrapper (useInView)
    │   │   └── Logo.tsx         # next/image of /logo/icon.png
    │   ├── auth/
    │   │   ├── AuthKit.tsx      # AuthCard, AuthHeader, Field, PasswordField, ConsentCheckbox, FormError, PrimaryButton, GoogleButton, Divider, AuthFooterLink, AuthRedirectOverlay
    │   │   ├── BrandPanel.tsx   # Left-hand rotating image panel on auth pages (hidden < 860px)
    │   │   └── GoogleGlyph.tsx  # Google "G" SVG
    │   ├── layout/Navbar.tsx    # ⚠️ Unused (old dark-theme design)
    │   ├── sections/Hero.tsx    # ⚠️ Unused (old dark-theme design)
    │   └── ui/Starfield.tsx     # ⚠️ Only imported by the unused Hero.tsx
    ├── hooks/
    │   └── useAuth.ts           # { user, profile, loading } from localBackend via useSyncExternalStore
    └── lib/
        ├── localBackend.ts      # Browser-local accounts, session, profiles, audits + change notification
        ├── auth.ts              # Auth/profile operations, tier pricing, member ID, error-message mapping
        ├── facts.ts             # Single source of truth for published facts (org, contact, strands, membership, conference, leadership, PENDING)
        └── trackFinder.ts       # Pathfinder Audit: profile fields, 5 questions, scoring, routing, result copy, payload, pending-audit storage
```

Approximate size: ~6,300 lines of TypeScript/CSS. Largest files: `track-finder/page.tsx` (619), `AIPEA.tsx` (604), `dashboard/page.tsx` (439), `facts.ts` (426), `trackFinder.ts` (377), `PageKit.tsx` (357), `AuthKit.tsx` (345), `checkout/page.tsx` (340), `globals.css` (335).


### 3. Component Breakdown & Responsibilities

**public/**: Static assets served directly. Photos use `next/image`; every path is a hardcoded string in the component that uses it.

**Image → location and usage:**

| Asset | Used by |
|---|---|
| `images/conference/optimized/hero-crowd-1..4.jpg`, `hero-main-alt.webp` | Homepage `Hero` slides (`AIPEA.tsx`) |
| `about-hero/story/team.webp`, `leader-ama.webp` | `/about` (`leader-ama.webp` is referenced from `LEADERSHIP` in `facts.ts`) |
| `membership-hero.webp`, `membership-community.webp` | `/membership` |
| `certification-hero.webp`, `certification-credential.webp` | `/certification`, `/certification/track-finder` hero |
| `events-hero.webp`, `events-stage.webp`, `conference-hall.jpg`, `gallery-02.webp` | `/events`, homepage `EventHighlight` |
| `resources-hero.webp`, `resources-workshop.webp` | `/resources` |
| `auth-conference.webp`, `auth-networking.jpg`, `auth-workshop.webp` | `BrandPanel` slides on `/sign-in` and `/sign-up` |
| `logo/icon.png` | `Logo.tsx` (nav, footer, dashboard, auth panel) |
| `docs/aipea-2026-prospectus.pdf` | Track Finder download (`PROSPECTUS_URL`) |
| ⚠️ Unreferenced | `certification-cpd.webp`, `gallery-01.webp`, `hero-banner.webp`, `hero-main.webp`, `leader-noreen.jpg`, `membership-benefits.webp`, `nav-*.webp` (5), `recognition.jpg`, `logo/AIPEA6.png`, `logo/aipea-mark.png`, `logo/aipea-horizontal.png`, `auth-side.jpg`, and the 5 root SVGs |

**src/app/**: The App Router tree.

**Root Layout (`app/layout.tsx`)**:
- The only Server Component that renders markup.
- Loads DM Sans twice via `next/font/google` (`--font-syne` weights 400–700, `--font-inter` weights 400–600, `display: swap`).
- Sets root `metadata`: `metadataBase` `https://www.aipea.co`, a single title and description, and Open Graph title/description/url. No per-page metadata exists.
- Sets `data-scroll-behavior="smooth"` on `<html>`: Next 16 no longer suppresses CSS smooth scrolling during route transitions, so this keeps page navigations instant while in-page anchors stay smooth.
- Injects a `beforeInteractive` inline script that strips Grammarly-style attributes from `<html>`/`<body>` (with a `MutationObserver` that disconnects after 3 s) to avoid extension-caused hydration warnings. `suppressHydrationWarning` is also set on both elements.
- Wraps children in `<Providers>`.

**Providers (`app/providers.tsx`)**: `ThemeProvider attribute="class" defaultTheme="system" enableSystem` and `MotionConfig reducedMotion="user"`. Reduced motion is handled here globally so components can render a deterministic `initial` state (branching `initial` on `useReducedMotion()` previously caused hydration mismatches).

**page.tsx files**: Every route file is `'use client'`. Content pages follow one pattern: `<PageShell>` → `<PageHero>` → a series of `<section style={{...SECTION}}><div style={INNER}>…` built from `SectionHeading` / `SplitFeature` / `FeatureGrid` / `StatBand` / `Reveal`, ending in `<CTASection>`.

**Route inventory:**

| Route | Shell | Data sources | Purpose |
|---|---|---|---|
| `/` | `SiteNav overDark` + `SiteFooter` (inside `AIPEA`) | `facts.ts` (`CONFERENCE`, `CONTACT`, `DNA`) | Landing page: Hero (auto-rotating slides) → PillarStrip → About → CoreValues → EventHighlight (live countdown) → Contact |
| `/about` | `PageShell` | `facts.ts` (`ORG`, `CONTACT`, `FIGURES`, `DNA`, `PURPOSE`, `WHY_WE_EXIST`, `STAKEHOLDER_STATEMENTS`, `LEADERSHIP`, `SECRETARIAT`) | Story, purpose, values, stakeholders, leadership, governance, contact (`#contact`) |
| `/membership` | `PageShell` | `facts.ts` (`MEMBERSHIP_BENEFITS`) + local `tiers` array | Why join (`#why`), tiers and benefits (`#tiers`) |
| `/certification` | `PageShell` | `facts.ts` (`STRANDS`, `ASSESSMENT_STAGES`) | Credential, strands and tracks (`#strands`), assessment flow |
| `/certification/track-finder` | `PageShell` | `trackFinder.ts`, `facts.ts`, `useAuth`, `auth.ts` | Pathfinder Audit (see §12.3) |
| `/events` | `PageShell` | `facts.ts` (`CONFERENCE`, `CONTACT`, `PAST_CONFERENCES`) | Conference 2027 (`#conference`), past editions, meetups/webinars marked "coming soon" |
| `/resources` | `PageShell` | `facts.ts` (`CONTACT`) | Templates and tools marked "coming soon" |
| `/sign-in` | Own split layout (`BrandPanel` + `AuthCard`) | `auth.ts` | Email/password sign-in |
| `/sign-up` | Same split layout | `auth.ts` | Free Associate account |
| `/dashboard` | Own `DashNav`, no footer | `useAuth`, `auth.ts` | Member home (see §12.2) |
| `/checkout` | Own layout, no chrome | `auth.ts` (pending signup), Paystack | ⚠️ Dormant (see §12.5) |

**Navigation**: Defined once in the `NAV` array at the top of `components/site/SiteNav.tsx` — a flat list of five links (About, Membership, Certification, Events, Resources), no dropdowns. The same array feeds the desktop bar and the mobile drawer. Footer columns (Membership, Explore, Institute, Account) live in `footerCols` in `SiteFooter.tsx`. The Track Finder is not in the nav; it is reached from `/certification`, the dashboard and direct links.

**src/components/**: All components are Client Components.
- **`AIPEA.tsx`**: The entire homepage in one file. Defines its own copies of the palette (`C`), `EASE`, `dis`/`bod`, a spacing scale `S`, `SECTION`, `INNER`, and its own `ScrollReveal`, `Reveal` and `SectionHeader` helpers instead of importing the shared ones. Imports the shared `SiteNav` and `SiteFooter`. Sections: `Hero` (slides rotate on a timer), `PillarStrip`, `About`, `CoreValues` (DNA cards), `EventHighlight` (uses `useCountdown(CONFERENCE.startDate)`), `Contact` (⚠️ non-functional form, §12.6).
- **`site/`**: Shared chrome and page kit, described in the table below.
- **`auth/`**: `AuthKit.tsx` provides form primitives for both auth pages; `BrandPanel.tsx` is the image panel (hidden below 860 px), which re-declares its own `ORANGE`/`NAVY_DARK`/`dis`/`bod` constants.
- **`layout/`, `sections/`, `ui/`**: ⚠️ Dead code from an earlier dark-theme design (`Navbar`, `Hero`, `Starfield`). These are the only files that rely on Tailwind utility classes.

| `site/` file | Exports | Used by |
|---|---|---|
| `tokens.ts` | `C` (palette incl. `orange #E8501A`, `navy #1B2A5E`, `navyDark #111c42`, `orangeOnDark #FF8A5B`), `EASE`, `dis`, `bod`, `INNER` (max-width 1400), `SECTION` (padding 72px 40px) | Every page except `checkout` and `AIPEA.tsx` |
| `PageKit.tsx` | `PageShell`, `PageHero`, `SectionHeading`, `FeatureGrid` (+ `Feature` type), `SplitFeature`, `StatBand`, `CTASection`, `PricingBreakdown` (+ `PriceTier`, `PriceRow`) | Content pages and the Track Finder |
| `SiteNav.tsx` | `SiteNav({ overDark })` — scroll-aware fixed bar, mobile drawer | `PageShell`, `AIPEA` |
| `SiteFooter.tsx` | `SiteFooter` | `PageShell`, `AIPEA` |
| `Reveal.tsx` | `Reveal({ from: 'up' \| 'left' \| 'right' \| 'scale', delay })` | Content pages, Track Finder |
| `Logo.tsx` | `Logo` | Nav, footer, dashboard, auth panel |

**src/hooks/**:
- **`useAuth.ts`**: Returns `{ user, profile, loading }`. Uses two `useSyncExternalStore` calls: one that is `false` on the server and during hydration and `true` once mounted (so pages never redirect on a session they have not read yet), and one subscribed to `localBackend.subscribe` with `snapshotRaw()` (a JSON string of session + profile, so referential equality is stable). Maps the stored `createdAt` to `MemberProfile.joinedAt`.

**src/lib/**:
- **`localBackend.ts`**: The only persistence layer. See §5 for the storage contract.
- **`auth.ts`**: The backend-facing API that pages call. `signUpAssociate`, `signInMember`, `signOutMember`, `updateOrganisation`, `saveScopeAudit`, `continueWithGoogle` (always throws), `completeGoogleRedirect` (always `false`), helpers (`generateMemberId`, `formatJoinDate`, `firstName`, `getAuthErrorMessage`), and the dormant paid-signup helpers (`TIER_PRICING`, `formatCedis`, `savePendingSignup`/`getPendingSignup`/`clearPendingSignup`, `saveFakePaidUser`).
- **`facts.ts`**: Exports `ORG`, `CONTACT`, `FIGURES`, `DNA`, `PURPOSE`, `WHY_WE_EXIST`, `STAKEHOLDER_STATEMENTS`, `Track`/`Strand` types, `STRANDS` (3 strands × 2 tracks), `TRIMESTER_DELIVERABLES`, `ASSESSMENT_STAGES`, `MEMBERSHIP`, `MEMBERSHIP_BENEFITS`, `CONFERENCE`, `PAST_CONFERENCES`, `LEADERSHIP`, `SECRETARIAT`, `PENDING`. Comments record source conflicts and the version chosen (for example CEA/SCEA over CEP/SCEP, SCCoS over SCSOP, Growth/Value/Impact over the five-value set). `MEMBERSHIP`, `TRIMESTER_DELIVERABLES` and `PENDING` are currently not imported by any page.
- **`trackFinder.ts`**: Profile option lists (`COUNTRIES`, `INDUSTRIES`, `REPORTING_LEVELS`, `DELIVERY_FORMATS`, `SPONSORSHIPS`, `EMPLOYER_FUNDED`), `AUDIT_QUESTIONS`, `tallyScores`, `routeDesignation`, `scoreAudit`, `resolveTrack`, `RESULT_COPY`, `buildPathfinderPayload`, `PROSPECTUS_URL`, pending-audit `sessionStorage` helpers, and `buildScopeAuditRecord`.

**src/app/globals.css**:
- `@import "tailwindcss"` and an `@theme` block of colour/font tokens.
- A `.aipea` wrapper class that scopes a reset, link reset and `::selection`. Applied by `PageShell` and `AIPEA`; not by `/dashboard`, `/sign-in`, `/sign-up` or `/checkout`.
- ~87 `aipea-*` hook classes (for example `aipea-dash-hero`, `aipea-feature-grid`, `aipea-contact-grid`, `aipea-signup-row`) that override inline grid layouts at breakpoints from 380 px to 1180 px. The file contains ~153 `!important` declarations, because inline styles can only be overridden that way.
- `prefers-reduced-motion: reduce` handling and keyframes.


### 4. State Management & Data Flow

**Content (build time):** All published content is TypeScript imported directly into Client Components. There is no fetching, parsing or CMS. Changing copy means editing `src/lib/facts.ts` (or the page file for page-specific copy) and redeploying.

**Client-side state:**
- Local UI state uses `useState` / `useRef` inside each page (form fields, step index, carousel index, countdown).
- URL state: `sign-in` and `sign-up` read `?next=` through `useSearchParams()` (wrapped in `<Suspense>` as Next requires). Anchors (`#contact`, `#strands`, `#tiers`, `#conference`, `#audit`) are used for in-page and cross-page deep links.
- There is no global store and no React Context beyond the two providers.

**Session and member data:**
- `localBackend.ts` is an external store: writes call `notify()` for same-tab listeners, and a `storage` event listener picks up changes from other tabs (any key starting with `aipea_local_`).
- `useAuth()` subscribes to that store and re-renders consumers when the session or profile changes.
- Pages never call `localBackend` directly; they go through `lib/auth.ts` (writes) and `hooks/useAuth.ts` (reads). This boundary is what allows a real backend to be reconnected without touching pages.

**Route protection:** Only `/dashboard`, and only on the client. When `useAuth()` finishes loading with no user, the page calls `router.push('/sign-in')`. While loading (or before a profile exists) it renders `LoadingScreen`. There is no middleware or proxy.

**Redirect safety:** `safeNextPath()` (duplicated in `sign-in/page.tsx` and `sign-up/page.tsx`) accepts only values that start with `/` and not `//`, blocking open redirects. The default is `/dashboard`.


### 5. API & Service Communication

#### Internal API

**None.** There are no `app/api/**` route handlers, no server actions and no `middleware`/`proxy`. All "backend" calls are synchronous `localStorage` operations wrapped in `async` functions in `lib/auth.ts`, so their signatures match the network-backed version they replaced.

#### Local backend contract (`src/lib/localBackend.ts`)

| Function | Behaviour |
|---|---|
| `createAccount(email, password, profile)` | Normalises email, validates format, requires password ≥ 6 chars, rejects duplicates (`auth/email-already-in-use`), creates `uid` (`local_<time36><rand>`), writes account + profile, signs in, notifies |
| `signIn(email, password)` | Looks up account; mismatch throws `auth/invalid-credential`; writes session |
| `signOutLocal()` | Removes the session key, notifies |
| `getSession()` / `getProfile(uid)` | Reads |
| `updateProfileFields(uid, fields)` | Shallow-merges into the stored profile, notifies |
| `addScopeAudit(uid, record)` | Stores an audit under `audit_<time36>`; returns the id (does not notify) |
| `subscribe(fn)` / `snapshotRaw()` | External-store plumbing for `useAuth` |

Errors are thrown as objects with a Firebase-style `code` so `getAuthErrorMessage()` keeps working.

#### Browser storage keys

| Key | Storage | Written by | Contents |
|---|---|---|---|
| `aipea_local_accounts` | localStorage | `createAccount` | `[{ uid, email, password }]` — ⚠️ plaintext passwords (demo only) |
| `aipea_local_profiles` | localStorage | `createAccount`, `updateProfileFields` | `Record<uid, StoredProfile>` |
| `aipea_local_session` | localStorage | `createAccount`, `signIn`; removed by `signOutLocal` | `{ uid, email, displayName }` |
| `aipea_local_audits` | localStorage | `addScopeAudit` | `Record<uid, Record<auditId, ScopeAuditRecord>>` |
| `aipea_pending_scope_audit` | sessionStorage | Track Finder (teaser "Sign in", or "Sign in instead" on step 2) | `{ horizon, scope, scores?, profile? }` — resumed after sign-in |
| `aipea_pending` | localStorage | `savePendingSignup` (never called) | Dormant checkout input |
| `aipea_fake_paid_user` | localStorage | `saveFakePaidUser` (checkout only) | Dormant; nothing reads it |

**Data model (`StoredProfile`):**

```
uid, name, email, country, organisation,
tier: 'Associate' | 'Professional' | 'Fellow'   (sign-up always writes 'Associate')
status: 'active' | 'pending_payment'            (only 'active' is ever written)
newsletterConsent: boolean                       (stored; nothing acts on it)
memberId: 'AIPEA-<year>-<5 digits>'              (client-side Math.random, no uniqueness check)
createdAt: ISO string                            (exposed to pages as joinedAt)
recommendedTrack: { acronym, name, strandId, strandName, scope, horizon } | null
```

**`ScopeAuditRecord`** (from `buildScopeAuditRecord`): `horizon`, `scope`, `trackAcronym`, `trackName`, `strandId`, `strandName`, `coreFocus`, `operationalHorizon`, `targetAccountability`, `coreValueDriver`, `bullets[3]`, `profile` (the full `AuditProfile` or `null`), `scores` (`{ pa, ea, cos, base, senior }` or `null`), `payload` (`PathfinderPayload`), `createdAt`. The `bullets` and `coreValueDriver` fields are shaped for an email template (`DYNAMIC_BULLET_1..3`, `KEY_CORE_VALUE_DRIVER`) that is not sent from this repo.

#### Previous backend (removed Firebase integration)

Kept as a reference for reconnecting a real backend; none of this code exists any more (removed in `fdc4668`).

- **Init:** `lib/firebase.ts` lazily created the app, Auth and Firestore through `getFirebaseApp()` / `getFirebaseAuth()` / `getFirebaseDb()` using six `NEXT_PUBLIC_FIREBASE_*` variables. Lazy init was deliberate so prerendering didn't fail when env vars were absent.
- **Auth:** `createUserWithEmailAndPassword` + `updateProfile`, then a write to `users/{uid}`. Google used `signInWithPopup`, falling back to `signInWithRedirect` on `popup-blocked` / `operation-not-supported-in-environment` (newsletter consent was parked in `localStorage` across the redirect). `completeGoogleRedirect()` finished that flow on auth-page mount, which is why the pages still call it.
- **`useAuth`:** subscribed to `onAuthStateChanged`, then a live `onSnapshot` of `users/{uid}`; `loading` stayed true until the profile for the current uid arrived.
- **Firestore model:**

  ```
  users/{uid}
    uid, name, email, country, tier ('Associate'), status ('active'),
    newsletterConsent, memberId, createdAt (serverTimestamp)
    recommendedTrack?: { acronym, name, strandId, strandName, scope, horizon,
                         auditedAt, latestAuditId }
  users/{uid}/scopeAudits/{auditId}
    horizon, scope, trackAcronym, trackName, strandId, strandName, coreFocus,
    operationalHorizon, targetAccountability, coreValueDriver, bullets[3], createdAt
  ```

- **Services that lived outside the repo** (need rebuilding or re-pointing with any new backend):
  - Firestore security rules that only let a client self-create `users/{uid}` with `tier: 'Associate'` and `status: 'active'`.
  - Cloud Function `onUserProfileCreated`, which sent the welcome email (Resend templates).
  - A Cloud Function triggered by new `scopeAudits` documents, which sent the post-audit email using `bullets` / `coreValueDriver`.
  - Firebase Console config: Google provider enabled, authorised domains set.

**Reconnecting:** re-implement `lib/auth.ts` and `hooks/useAuth.ts` against the new service, keeping their exported signatures and the `{ code }` error shape. Pages need no changes. The current `StoredProfile` adds `organisation`, and `ScopeAuditRecord` adds `profile`, `scores` and `payload`, compared with the Firestore model above.

#### External Services

- **Vercel**: Production host. Deployed by GitHub Actions (§8).
- **Paystack** (dormant): Inline JS loaded via `next/script` on `/checkout` with a hardcoded **test** public key. No server-side verification exists.
- **Google Fonts**: Self-hosted at build time by `next/font/google`.
- **LinkedIn**: The only social link (`CONTACT.linkedin`).
- **mailto:** links: `secretariat@aipea.co` (contact details, and the Track Finder "Request justification pack" email).

### Observability & backend logs

There is no logging, error tracking, analytics or health endpoint.

| Question | Where to look |
|----------|----------------|
| Did a deploy run? | GitHub → Actions → "Deploy to Vercel", or the Vercel dashboard |
| Is the site up? | Load https://www.aipea.co (no uptime monitor configured) |
| What does a member's account contain? | Their own browser only: DevTools → Application → Local Storage → `aipea_local_*` |
| Did a contact form message arrive? | It did not; the form does not send (§12.6) |
| Runtime errors in production | Not captured anywhere; browser console only |

### 6. Third-Party Services and Keys

**No environment variables are required** to run or build the site. `.env*` is gitignored except `.env.example` (which does not currently exist).

**GitHub Actions secrets** (repo settings, used by `deploy.yml`):
- `VERCEL_TOKEN`: Vercel CLI token.
- `VERCEL_ORG_ID`: Vercel team/org id.
- `VERCEL_PROJECT_ID`: Vercel project id.

**Hardcoded in source:**
- `PAYSTACK_PK` in `src/app/checkout/page.tsx`: a Paystack **test** public key (`pk_test_…`). Public keys are not secret, but the live-key swap is untracked and should move to `NEXT_PUBLIC_PAYSTACK_PUBLIC_KEY` when checkout is revived.
- `metadataBase` / Open Graph URL `https://www.aipea.co` in `src/app/layout.tsx`.

**Removed:**
- `NEXT_PUBLIC_FIREBASE_*` (six variables): removed with the Firebase integration in `fdc4668`. Any copies still configured in Vercel are unused.

### 6.5 SEO profile & link previews

| Item | Status |
|---|---|
| `metadataBase` | `https://www.aipea.co` (hardcoded in `layout.tsx`) |
| Title / description | One global pair for every page |
| Open Graph | Title, description, `type: website`, url. **No `og:image`**, so crawlers pick an image themselves (or none) |
| Twitter card | Not set |
| Favicon | `src/app/icon.png` (App Router file convention) |
| Per-page metadata | Not possible today: every page is a Client Component, and `metadata` / `generateMetadata` exports need a Server Component page. A thin server `page.tsx` that renders a client view would unlock this |
| `robots.txt` / `sitemap.xml` | None |
| Canonical URLs / structured data | None |
| `not-found` / `error` / `loading` UI | None (Next defaults) |


### 7. Diagrams (Mermaid)

a. High-Level Component & Data Flow

```mermaid
graph TD
    subgraph Browser
        U[Visitor / Member] --> Pages[Client Component pages]
        Pages --> Kit[site/ PageKit, SiteNav, SiteFooter, tokens]
        Pages --> Facts[lib/facts.ts + lib/trackFinder.ts]
        Pages -- writes --> Auth[lib/auth.ts]
        Pages -- reads --> Hook[hooks/useAuth.ts]
        Auth --> Local[lib/localBackend.ts]
        Hook -- useSyncExternalStore --> Local
        Local <--> LS[(localStorage aipea_local_*)]
        Pages <--> SS[(sessionStorage pending audit)]
    end

    subgraph Build and Hosting
        Git[git push main] --> GHA[GitHub Actions deploy.yml]
        GHA --> Vercel[Vercel: next build --webpack, static shells]
    end

    Vercel -- serves HTML/JS --> Pages

    style Local fill:#FCF3CF,stroke:#F1C40F,stroke-width:2px
    style Facts fill:#D6EAF8,stroke:#2E86C1,stroke-width:2px
    style LS fill:#FDEDEC,stroke:#CB4335,stroke-width:2px
```

b. Content Flow (facts.ts to page)

```mermaid
graph LR
    A[Client documents: CI, ABT, DES, TF, DD, PRO, CS] --> B[Developer edits src/lib/facts.ts with a source citation]
    B --> C{Fact confirmed?}
    C -- Yes --> D[Exported constant]
    C -- No --> E[PENDING registry: UI says 'coming soon']
    D --> F[Client Component pages import it]
    F --> G[git push main → Vercel build]
    G --> H[Static shell hydrated in the browser]

    style B fill:#E8DAEF,stroke:#8E44AD,stroke-width:2px
    style E fill:#FDEDEC,stroke:#CB4335,stroke-width:2px
```

c. Sign-up / Sign-in Flow

```mermaid
graph TD
    A[/sign-up or /sign-in?next=path/] --> B[safeNextPath: must start with / and not //]
    B --> C{Submit}
    C --> D[Client-side if-checks]
    D -- Invalid --> E[FormError]
    D -- Valid --> F[lib/auth.ts signUpAssociate / signInMember]
    F --> G[localBackend createAccount / signIn]
    G -- throws code --> H[getAuthErrorMessage → FormError]
    G -- ok --> I[Session written + notify]
    I --> J[AuthRedirectOverlay → router.push next]
    C -.->|Google button| K[continueWithGoogle throws auth/operation-not-allowed]
    K --> H

    style F fill:#FCF3CF,stroke:#F1C40F,stroke-width:2px
    style G fill:#D1F2EB,stroke:#1ABC9C,stroke-width:2px
```

d. Pathfinder Audit (Track Finder) Flow

```mermaid
graph TD
    Q[5 scored questions] --> T[tallyScores → pa, ea, cos, base, senior]
    T --> R[routeDesignation: strand = max of PA/EA/CoS, ties PA→EA→CoS; level = Senior only if senior > base]
    R --> RT[resolveTrack → STRANDS index horizon-1, track A or B + RESULT_COPY]
    RT --> U{Signed in?}
    U -- yes --> P[buildPathfinderPayload → full result card]
    U -- no --> TZ[Teaser: confetti, designation, why this fits you; focus + capstone locked]
    TZ -- Sign in --> PE[sessionStorage pending audit incl. scores → /sign-in?next=/certification/track-finder]
    PE --> RS[Back on Track Finder: effect resumes, shows result, saves once]
    TZ -- Create a free account --> S1[Step 1: Bio & contact + password + newsletter consent]
    S1 --> S2[Step 2: Organisational context]
    S2 --> SU[signUpAssociate]
    SU -- email already in use --> PE
    SU -- ok --> P
    P --> SA[saveScopeAudit → addScopeAudit + recommendedTrack/country/organisation on profile]
    RS --> SA
    SA --> D[Saved state → link to /dashboard]
    P -.->|sponsorship = Employer-funded| JP[Request justification pack mailto]

    style R fill:#FCF3CF,stroke:#F1C40F
    style SA fill:#A9DFBF,stroke:#229954
    style PE fill:#E8DAEF,stroke:#8E44AD
    style TZ fill:#FDEBD0,stroke:#E8501A
```

e. Module dependency graph

```mermaid
graph LR
    layout[app/layout] --> providers[app/providers]
    home[app/page] --> AIPEA[components/AIPEA]
    AIPEA --> nav[site/SiteNav]
    AIPEA --> footer[site/SiteFooter]
    AIPEA --> facts[lib/facts]
    content[about, membership, certification, events, resources] --> kit[site/PageKit + tokens + Reveal]
    content --> facts
    tf[certification/track-finder] --> kit
    tf --> useAuth[hooks/useAuth]
    tf --> auth[lib/auth]
    tf --> finder[lib/trackFinder]
    authpages[sign-in, sign-up] --> authkit[auth/AuthKit + BrandPanel]
    authpages --> auth
    dash[dashboard] --> useAuth
    dash --> auth
    checkout[checkout] --> auth
    auth --> local[lib/localBackend]
    auth --> finder
    finder --> facts
    useAuth --> local
```

There are no circular imports.


### 8. Deployment & CI/CD

**Deployment Platform: Vercel (production)**

Production metadata points at **https://www.aipea.co**.

**Deploy flow:**
```
git push origin main
        ↓
GitHub Actions: .github/workflows/deploy.yml ("Deploy to Vercel")
        ↓
ubuntu-latest, Node 20, npm ci
        ↓
npx vercel --prod --yes --token $VERCEL_TOKEN   (Vercel builds with next build --webpack)
        ↓
Live at https://www.aipea.co
```

**Local commands (PowerShell):**
```powershell
npm install
npm run dev        # next dev --webpack  → http://localhost:3000
npm run build      # next build --webpack
npm run start      # serve the production build
npm run lint       # eslint
npx tsc --noEmit   # typecheck (no npm script for it)
```

**Branching Strategy:**
* **Branches**: `main` (production; deploys on push), `develop` (integration; current working branch).
* **Remotes**: `origin` (this repo) and `upstream` (with `main` and `init` branches).
* **CI**: ⚠️ The only workflow deploys. It does **not** run lint, typecheck or build first, so a broken commit on `main` reaches production if Vercel's own build succeeds.
* **Local gate (recommended before merging to `main`)**: `npx tsc --noEmit` → `npm run lint` → `npm run build`.

**Status at time of writing (develop @ `27deb8e`):**
* ✅ `npx tsc --noEmit` passes.
* ❌ `npm run lint` fails with **3 errors**, all `react-hooks/set-state-in-effect`: `src/app/checkout/page.tsx:77`, `src/app/sign-in/page.tsx:31`, `src/app/sign-up/page.tsx:39` (synchronous `setState` at the top of an effect — the Google redirect check on auth pages, the pending-signup load on checkout).
* 🔲 `npm run build` was not run for this document.

**Staging:** None configured. Vercel preview deployments are not wired to `develop` by the workflow.


### 9. Performance & Accessibility

**Performance:**
- **Rendering**: Every route is a Client Component, so even static marketing pages ship and hydrate the full React + Framer Motion tree. Converting content pages to Server Components (with small client islands for animation) is the largest available win, and would also enable per-page metadata.
- **Images**: `next/image` for photos (default optimisation; `next.config.ts` sets no custom formats or sizes). Assets are pre-optimised under `public/images/conference/optimized/`. ~16 unreferenced images and logos still ship in `public/`.
- **Fonts**: `next/font/google` with `display: swap`. DM Sans is requested twice with overlapping weights.
- **Bundle**: No `optimizePackageImports` or other tuning in `next.config.ts`.
- **CSS**: One global stylesheet carrying all responsive overrides for every page.

**Accessibility:**
- Global `MotionConfig reducedMotion="user"` plus a `prefers-reduced-motion` block in `globals.css`. The Track Finder confetti and step scrolling check reduced motion explicitly.
- Contrast-aware tokens (`orangeOnDark #FF8A5B` for orange text on navy).
- Track Finder: progress bars expose `role="progressbar"` with `aria-valuenow`; option buttons use `aria-pressed`; profile choice groups use `role="radiogroup"` / `role="radio"` / `aria-checked`; validation errors use `role="alert"`.
- Fixed nav offset: `scroll-padding-top` so anchor targets are not hidden under the 76 px nav.
- Gaps: the homepage contact form inputs have labels without `htmlFor`/`id` association; the sign-in "Forgot password?" hint is a non-interactive `<span>`; several hover effects are implemented with `onMouseEnter`/`onMouseLeave` and have no focus equivalent.


### 10. Current Implementation Status

**Implemented Features:**
- ✅ Next.js 16.2.9 App Router with TypeScript (strict) and webpack builds
- ✅ Marketing site: home, about, membership, certification, events, resources, all sourced from `facts.ts` with a `PENDING` registry for unconfirmed facts
- ✅ Shared page kit (`PageShell`, `PageHero`, `SectionHeading`, `FeatureGrid`, `SplitFeature`, `StatBand`, `CTASection`, `PricingBreakdown`) and single-source navigation (`NAV`)
- ✅ Responsive layouts via `aipea-*` hook classes in `globals.css`; mobile nav drawer
- ✅ Reduced-motion-safe animation with deterministic SSR output
- ✅ Free Associate sign-up and email/password sign-in with safe `?next=` redirects (browser-local only)
- ✅ Member dashboard: greeting, credential card, member ID, join date, country, editable organisation, stats row, Track Finder prompt, status-tagged feature roadmap, sign-out
- ✅ **Pathfinder Audit** (`/certification/track-finder`): five scored questions first, spec decision tree, designation teaser with a sign-in / create-account gate, two profile steps that double as Associate sign-up, result card with designation, strand, duration, primary focus, fit bullets and capstone, prospectus download, employer-funded justification-pack request, automatic save-to-profile with sign-in resume
- ✅ Events page with the 2027 conference, live countdown on the homepage, and a past-conferences list ready for per-year video links
- ✅ Vercel deployment on push to `main`

**Not implemented / placeholders:**
- 🔲 Real backend (accounts, sessions, profiles and audits are per-browser only)
- 🔲 Google sign-in (button present, always reports unavailable)
- 🔲 Password reset ("Forgot password?" is plain text)
- 🔲 Contact form delivery (homepage form only toggles a "Message sent" state)
- 🔲 Any email (welcome, post-audit, newsletter) — `newsletterConsent` is stored but unused
- 🔲 Paid membership (Professional/Fellow route to `/about#contact`; `/checkout` is unreachable and unverified)
- 🔲 Member directory, CPD tracker, course library, member events (dashboard roadmap cards only)
- 🔲 Per-designation prospectuses and the "Letter to Your Boss" PDF pack (`hr_justification_pack` is `null`; the UI falls back to a `mailto:`)
- 🔲 Legal pages (privacy, terms, refund, cookies) — listed in `PENDING.legalPolicies`
- 🔲 Tests, CI quality gate, analytics, error tracking, `robots`/`sitemap`, custom 404

**Known issues:** the full list (46 open items with severity, location and source) is in **`setup/issues-log.md`**. The ones that matter most:

| ID | Issue |
|---|---|
| ISS-001 | Homepage contact form shows "Message sent" but sends nothing |
| ISS-002 | No password recovery ("Forgot password?" is plain text) |
| ISS-003 / ISS-011 | Accounts are browser-local, with plaintext passwords in `localStorage` |
| ISS-038 | CI deploys to production with no lint / typecheck / build gate |
| ISS-019 | Lint fails with 3 `react-hooks/set-state-in-effect` errors |
| ISS-008 | Conference "Register interest" creates a membership account instead |
| ISS-017 | Dormant checkout promises perks the client has withdrawn |
| ISS-020 / ISS-021 / ISS-022 | Duplicated tokens, tier data and designation acronyms outside their single source |
| ISS-023 | `STRANDS` array order silently drives audit results |
| ISS-043 / ISS-044 | Global-only SEO metadata; no legal pages despite collecting sign-ups |

**Areas for Future Enhancement:**
- 📝 Reconnect a backend behind `lib/auth.ts` and `hooks/useAuth.ts` (the only two files that need to change), with server-side member ID generation and password reset.
- 📝 Wire the contact form to a real endpoint (an `app/api/contact` route handler or a form service) with validation (use the already-installed `zod`).
- 📝 Move content pages to Server Components to cut client JS and enable per-page metadata, `og:image`, `sitemap.ts` and `robots.ts`.
- 📝 Add a CI job (`tsc --noEmit`, `lint`, `build`) that gates the deploy job.
- 📝 Add unit tests for the pure functions: `tallyScores`, `routeDesignation`, `resolveTrack`, `buildPathfinderPayload`, `safeNextPath`, `getAuthErrorMessage`.
- 📝 Consolidate tokens (`AIPEA.tsx`, `BrandPanel.tsx`, `checkout`) onto `site/tokens.ts`, and tier data onto `facts.ts`.
- 📝 Split `AIPEA.tsx` into per-section components (see §11).
- 📝 Revive `/checkout` only with server-side Paystack verification and an env-configured public key.

This architecture is a deliberately thin, backend-free frontend: every external dependency has been pushed behind `lib/auth.ts`, `hooks/useAuth.ts` and `lib/facts.ts`, so the next stage of work is mostly reconnecting those seams rather than restructuring pages.

### 11. Architecture Conventions

#### Content rule
Every number, name, date, price or benefit shown in the UI comes from `src/lib/facts.ts`, and each entry cites the client document that confirms it. If the client has not confirmed something, it goes in `PENDING` and the UI says it is "coming" without inventing a value. ISS-021, ISS-022 and ISS-017 in `setup/issues-log.md` list the places that currently break this rule.

#### Backend seam
Pages talk to `lib/auth.ts` (writes and helpers) and `hooks/useAuth.ts` (reads) only. `lib/localBackend.ts` is an implementation detail behind them. Keep new persistence behind the same seam.

#### Page structure
- Content pages: `<PageShell>` → `<PageHero>` → sections using `{ ...SECTION }` + `INNER` and the `PageKit` building blocks → `<CTASection>`.
- Auth pages: `BrandPanel` + `AuthCard` with `AuthKit` primitives, wrapped in `<Suspense>` because they read `useSearchParams()`.
- New content pages also need a link in `NAV` (`SiteNav.tsx`) and, if relevant, `footerCols` (`SiteFooter.tsx`).

#### Styling rules
- Base layout goes in inline `style` objects using tokens from `site/tokens.ts` (`C`, `dis`, `bod`, `EASE`, `INNER`, `SECTION`).
- Responsive changes need an `aipea-*` className on the element and a matching `!important` override in `globals.css` (inline styles cannot hold media queries). Group new rules with the page area they belong to.
- Use `C.orangeOnDark` for orange text on navy backgrounds.

#### Animation rules
- Render a deterministic `initial` state; do not branch `initial` on `useReducedMotion()` (it causes hydration mismatches). Reduced motion is handled globally by `MotionConfig`.
- Use `Reveal` from `site/Reveal.tsx` for scroll-in effects.

#### Naming rules
- Components and files: PascalCase matching the export (`PageKit.tsx` exports several related components).
- CSS hook classes: `aipea-<area>-<element>` (for example `aipea-dash-hero`).
- Storage keys: `aipea_local_*` for backend data (the `storage` listener depends on this prefix), `aipea_pending*` for in-flight flows.


### 12. Member Platform Workflows

#### 12.1 Sign-up and sign-in

1. Visitor opens `/sign-up` (optionally `?next=/path`). Fields: full name, email, country, organisation, password (≥ 6 characters), newsletter consent.
2. Client checks run in order and stop at the first error.
3. `signUpAssociate()` → `createAccount()` writes the account, an `Associate` / `active` profile with a generated `memberId`, and the session.
4. `AuthRedirectOverlay` shows ("Creating your member dashboard" or "Saving your track audit" when `next` is not `/dashboard`) and the router pushes to `next`.
5. `/sign-in` does the same with `signInMember()`. Wrong email or password both map to "Incorrect email or password."
6. On mount, both pages call `completeGoogleRedirect()`, which always resolves `false` today (kept so a real Google redirect flow can slot back in).

#### 12.2 Dashboard

1. `useAuth()` loads. While loading, or if the profile is missing, `LoadingScreen` renders. If there is no session, the page redirects to `/sign-in`.
2. The hero shows a time-of-day greeting, first name, a "Compare membership tiers" link (`/membership#tiers`), "Active Member" and tier badges, member ID, join month, country, and an inline-editable organisation (`updateOrganisation()`).
3. `CredentialCard` renders the member's digital card.
4. Stats row: CPD progress (fixed at 0 hours, pending a CPD framework), membership status, recommended track (from `profile.recommendedTrack`), member since.
5. Track Finder prompt: "Start the Track Finder" or "View or retake audit".
6. Roadmap cards (Member Directory, CPD Tracker, Events & Conferences: `Building`; Course Library: `Planned`) are a hardcoded array and are not interactive.
7. Sign-out calls `signOutMember()` and returns to `/`.

#### 12.3 Pathfinder Audit (`/certification/track-finder`)

**Stages:** `questions` → (signed out) `teaser` → `bio` → `org` → `result`; (signed in) `questions` → `result`.

1. **Five questions** (`AUDIT_QUESTIONS`): primary horizon & focus, financial authority, governance & meetings, technology & automation, stakeholder leadership. Each option adds points to `pa` / `ea` / `cos` (axis 1, strand) and `base` / `senior` (axis 2, level). Back navigation is supported from question 2 onwards. The page opens straight on question 1.
2. **Teaser** (signed out only): confetti and a "Congratulations!" card with the designation, acronym, strand and duration, plus the three "why this fits you" bullets. The primary focus and capstone stay locked behind "Do you want to know more about the training focus and capstone you need to unlock your next level?" and two actions. **Sign in to unlock** stores the pending audit (horizon, scope, scores) and goes to `/sign-in?next=/certification/track-finder`. **New here? Create a free account** opens the profile steps. "Retake the audit" returns to question 1.
3. **Bio & contact** (step 1 of 2, signed out only): full name, email, optional phone/WhatsApp, country (select from `COUNTRIES`), city, password (≥ 6 characters) and newsletter consent.
4. **Professional & organisational context** (step 2 of 2): job title, employer, industry, reporting level, delivery format (in-person Accra or live online), sponsorship pathway. Submitting calls `signUpAssociate()` (name, email, country, employer as `organisation`, password, consent), then reveals the result and saves the audit. If the email is already registered, the error offers "Sign in instead", which stores the pending audit with the profile answers and follows the sign-in path. The standalone `/sign-up` page is unchanged and still serves visitors who don't come through the audit.
5. **Routing** (`routeDesignation`): the strand with the highest score wins, ties resolving PA → EA → CoS; the senior track is chosen only when `senior > base`.
6. **Designation matrix** (from `STRANDS` in `facts.ts`):

   | Horizon / strand | Scope A (base) | Scope B (senior) |
   |---|---|---|
   | 1 · Personal Assistant (6 months) | CERTPA — Certified Personal Assistant | SCPA |
   | 2 · Executive Assistant (9 months) | CEA | SCEA |
   | 3 · Chief of Staff (12 months) | CCoS | SCCoS |

7. **Result card** (driven by `buildPathfinderPayload`): designation title and acronym, strand, duration, primary focus (SCEA has a spec-supplied override; others use the strand focus), three "why this fits you" bullets, and the capstone project.
8. **Save** happens automatically when the full result is revealed: `saveScopeAudit(horizon, scope, profile, scores)` stores the audit record and updates `recommendedTrack`, plus `country` and `organisation` from the audit profile when present. Signed-in members save with a profile built from their stored name, email, country and organisation. After the sign-in redirect, a ref-guarded effect reads the pending audit (including `scores`), shows the result and saves it once. If a save fails, the error and a "Save my results" retry button are shown.
9. **Next steps**: "Download prospectus" (single PDF for all designations today); when the sponsorship answer is "Employer / Corporate-Funded" or after saving, a "Justify corporate funding" card links to a pre-filled `mailto:` request for the "Letter to Your Boss" pack.
10. **Retake** clears answers and the result and returns to question 1 (profile answers are kept). A signed-in retake saves the new result automatically.

#### 12.4 Membership tiers

- Associate: free, links to `/sign-up`.
- Professional (Ghc 1,200) and Fellow (Ghc 2,000): "Contact us" → `/about#contact`. Handled offline by the Secretariat.

#### 12.5 Paid checkout (dormant)

`/checkout` reads a `PendingSignup` from `localStorage` (`aipea_pending`). Nothing calls `savePendingSignup`, so the page redirects to `/sign-up` immediately. If reached with data: the free tier creates a real local account; paid tiers open the Paystack inline popup with the test key, and the callback writes a fake user to `aipea_fake_paid_user` (which nothing reads) before redirecting to `/dashboard`. **No payment is verified and no paid account is created.**

#### 12.6 Homepage contact form

Inputs are uncontrolled and unvalidated. "Send message" calls `setSubmitted(true)`, which swaps in a "Message sent" confirmation. No request is made. The left panel shows `secretariat@aipea.co` and "Accra, Ghana" from `CONTACT`, and links to `/sign-up`.


### 13. Quick orientation for a new developer

1. **Read `AGENTS.md` first.** This Next.js version differs from older conventions; the docs are in `node_modules/next/dist/docs/` once dependencies are installed.
2. **Change copy, prices, dates or names:** edit `src/lib/facts.ts` first, then check the known duplicates (`membership/page.tsx` tiers, `auth.ts` `TIER_PRICING`, the Track Finder matrix, and `TIER_PERKS` in checkout — ISS-021, ISS-022, ISS-017).
3. **Change the nav or footer:** `NAV` in `src/components/site/SiteNav.tsx` and `footerCols` in `SiteFooter.tsx`.
4. **Add a content page:** copy the structure of `src/app/about/page.tsx` (`PageShell`, `PageHero`, `SectionHeading`, …, `CTASection`), then add it to `NAV`.
5. **Adjust responsive behaviour:** the base layout is inline in the TSX, the breakpoints are in `globals.css`. Find the `aipea-*` className on the element and edit its rules (with `!important`).
6. **Touch auth or member data:** go through `src/lib/auth.ts` and `src/hooks/useAuth.ts` only. Everything is browser-local today (§5).
7. **Change Track Finder questions, scoring or result copy:** `src/lib/trackFinder.ts` (`AUDIT_QUESTIONS`, `routeDesignation`, `RESULT_COPY`). Designation names and capstones come from `STRANDS` in `facts.ts`, whose order is load-bearing (ISS-023).
8. **Don't assume these are in use:** `components/layout/Navbar.tsx`, `components/sections/Hero.tsx`, `components/ui/Starfield.tsx`, `/checkout`, `zod`. They aren't.
9. **Before pushing to `main`:** run `npx tsc --noEmit`, `npm run lint` and `npm run build` locally; CI won't (ISS-038).
10. **Found or fixed an issue?** Update `setup/issues-log.md` (add a new `ISS-` row, or move a fixed one to *Resolved*).

### 14. Error-Fix Reporting Rule
Whenever you resolve a test failure, lint/type error or runtime error, append a short "Fix Report" before stopping. Use this template:

Fix Report
• Error: paste the original error message or assertion
• Cause: one-sentence root-cause diagnosis
• Fix: concise description of the code change
• Files: file(s) touched
