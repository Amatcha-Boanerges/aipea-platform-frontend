# Issues Log

Issues found while documenting the codebase (branch `develop` @ `27deb8e`, Dec 2026). Every open item below was re-checked against the current source; items from the earlier root `ARCHITECTURE.md` audit that no longer apply are listed separately under *Resolved or obsolete*.

**Severity:** High = user-facing breakage, data loss or security risk · Medium = correctness, maintainability or process risk · Low = cleanup or polish.

**Source:** `A` = root `ARCHITECTURE.md` audit · `S` = `setup/architecture.md` audit · `A+S` = both.

---

## Open issues

### Functional / user-facing

| ID | Sev | Issue | Location | Source |
|---|---|---|---|---|
| ISS-001 | High | **Homepage contact form sends nothing.** Inputs are uncontrolled and unvalidated; "Send message" only calls `setSubmitted(true)` and shows "Message sent". Visitors believe they contacted AIPEA. | `src/components/AIPEA.tsx` (`Contact`) | A+S |
| ISS-002 | High | **No password recovery.** "Forgot password?" is a plain `<span>` hint with no handler. | `src/app/sign-in/page.tsx:103` | A+S |
| ISS-003 | High | **Accounts are browser-local only.** Accounts, session, profiles and audits live in `localStorage`; switching browser/device or clearing storage loses the account. No backend is connected. | `src/lib/localBackend.ts` | S |
| ISS-004 | Medium | **Google sign-in button is shown but always fails** with "Google sign-in isn't available right now". | `src/lib/auth.ts` (`continueWithGoogle`), sign-in / sign-up pages | S |
| ISS-005 | Medium | **Stale dashboard copy.** Track Finder prompt says "Two questions map…" and "Results save to your profile and email". The audit is now two profile steps + five questions, and no email is sent. | `src/app/dashboard/page.tsx:410` | S |
| ISS-006 | Medium | **Resumed audits lose their scores.** After the sign-in redirect, the resume effect calls `saveScopeAudit(horizon, scope, profile)` without `scores`; the pending `sessionStorage` payload doesn't store them, so the record saves `scores: null`. | `src/app/certification/track-finder/page.tsx:74`, `src/lib/trackFinder.ts` (`PendingScopeAudit`) | S |
| ISS-007 | Medium | **"Active Member" badge for every profile**, regardless of `status`. | `src/app/dashboard/page.tsx:338` | A+S |
| ISS-008 | Medium | **Conference "Register interest" goes to membership sign-up.** There is no conference interest capture; the CTA creates an Associate account instead. | `src/app/events/page.tsx:105` | S |
| ISS-009 | Low | **No email is ever sent**, though `newsletterConsent` is collected and stored, and audit records are shaped for an email template (`DYNAMIC_BULLET_1..3`). | `src/lib/auth.ts`, `src/lib/trackFinder.ts` | A+S |
| ISS-010 | Low | **Paid tiers have no self-serve path.** Professional / Fellow link to `/about#contact` (email + LinkedIn only). Acceptable interim, but there is no application form. | `src/app/membership/page.tsx:66-67` | A |

### Security / data integrity

| ID | Sev | Issue | Location | Source |
|---|---|---|---|---|
| ISS-011 | High | **Plaintext passwords in `localStorage`** (`aipea_local_accounts`). Demo only; must not ship to real users. | `src/lib/localBackend.ts` | S |
| ISS-012 | Medium | **Member ID generated client-side** with `Math.random()` (`AIPEA-<year>-<5 digits>`, ~90,000 values/year), no uniqueness check, client-controlled. | `src/lib/auth.ts` (`generateMemberId`) | A+S |
| ISS-013 | Medium | **Dashboard protection is client-side only** (redirect in `useEffect`); no middleware/proxy. Fine for local demo data, not for real member data. | `src/app/dashboard/page.tsx:290` | A+S |
| ISS-014 | Low | **Password policy is 6 characters minimum.** | `src/lib/localBackend.ts`, `src/app/sign-up/page.tsx` | A |

### Dormant checkout

| ID | Sev | Issue | Location | Source |
|---|---|---|---|---|
| ISS-015 | Medium | **`/checkout` is unreachable and unverified.** Nothing calls `savePendingSignup`, so it redirects to `/sign-up`; if reached, paid tiers "succeed" via `saveFakePaidUser` with no payment verification and nothing reads the fake user. | `src/app/checkout/page.tsx`, `src/lib/auth.ts` | A+S |
| ISS-016 | Medium | **Paystack test public key hardcoded** (`pk_test_…`); live-key swap untracked. Should be `NEXT_PUBLIC_PAYSTACK_PUBLIC_KEY`. | `src/app/checkout/page.tsx:42` | A+S |
| ISS-017 | Medium | **Checkout perks contradict confirmed facts.** `TIER_PERKS` promises "CPD hours tracker" and "Digital membership certificate", both explicitly removed in `facts.ts` / `membership/page.tsx`. | `src/app/checkout/page.tsx:59-63` | S |
| ISS-018 | Low | `'pending_payment'` status, `PendingSignup`, `TIER_PRICING`, `formatCedis`, `FakePaidUser` exist only for the dormant path. | `src/lib/auth.ts`, `src/lib/localBackend.ts` | A |

### Code quality / maintainability

| ID | Sev | Issue | Location | Source |
|---|---|---|---|---|
| ISS-019 | Medium | **Lint fails: 3 errors**, all `react-hooks/set-state-in-effect` (synchronous `setState` at the top of an effect). | `src/app/checkout/page.tsx:77`, `src/app/sign-in/page.tsx:31`, `src/app/sign-up/page.tsx:39` | S |
| ISS-020 | Medium | **Duplicated design tokens.** `AIPEA.tsx`, `BrandPanel.tsx` and `checkout/page.tsx` re-declare colours, `EASE` and font stacks; `dashboard/page.tsx` aliases every token; `AIPEA.tsx` re-implements `Reveal`/`ScrollReveal`/`SectionHeader`. | listed files vs `src/components/site/tokens.ts`, `Reveal.tsx` | A+S |
| ISS-021 | Medium | **Duplicated tier data** breaks the `facts.ts` single-source rule: `MEMBERSHIP.tiers` (unused) in `facts.ts`, `tiers` in `membership/page.tsx`, numeric `TIER_PRICING` in `auth.ts`; currency notation differs (`₵` vs `Ghc`). | `src/lib/facts.ts`, `src/app/membership/page.tsx`, `src/lib/auth.ts` | A+S |
| ISS-022 | Medium | **Track Finder matrix hardcodes the six acronyms** ("How placement works") instead of reading `STRANDS`. | `src/app/certification/track-finder/page.tsx:403-407` | S |
| ISS-023 | Medium | **`STRANDS` order is load-bearing.** `resolveTrack` uses `STRANDS[horizon - 1]` and `tracks[scope === 'A' ? 0 : 1]`; reordering `facts.ts` silently changes audit results. | `src/lib/trackFinder.ts` (`resolveTrack`) | A+S |
| ISS-024 | Low | **`safeNextPath` copy-pasted** in both auth pages. | `src/app/sign-in/page.tsx`, `src/app/sign-up/page.tsx` | S |
| ISS-025 | Low | **"Join AIPEA" / sign-in CTAs hardcoded** in ~12 places (nav, footer, homepage, about, events, resources, membership, sign-in). | see grep for `href="/sign-up"` | A |
| ISS-026 | Medium | **Everything is a Client Component.** Static marketing pages ship and hydrate the full React + Framer Motion tree, and cannot export per-page `metadata`. | all `src/app/**/page.tsx` | A+S |
| ISS-027 | Medium | **Fragile styling split.** Base layout is inline in TSX; breakpoints are ~87 `aipea-*` classes with ~153 `!important` overrides in one global CSS file. `.aipea section` blanket rules already needed counter-overrides. | `src/app/globals.css` | A+S |
| ISS-028 | Low | **Tailwind 4 installed but effectively unused** by live pages (only dead components use utility classes). | `globals.css`, `package.json` | A+S |
| ISS-029 | Low | **Homepage is a single 604-line file** with 6 sections and private helpers. | `src/components/AIPEA.tsx` | A+S |
| ISS-030 | Low | **Inconsistent page shells.** Content pages use `PageShell`; auth pages a split layout; dashboard its own `DashNav` with only a logo link home, no site nav and no footer; checkout no chrome. `.aipea` scoped reset not applied to dashboard/auth/checkout. | `src/app/dashboard`, `sign-in`, `sign-up`, `checkout` | A |
| ISS-031 | Low | **Naming drift.** `--font-syne` / `--font-inter` both load DM Sans; DM Sans requested twice with overlapping weights; `next-themes` uses `defaultTheme="system"` on a light-only site. | `src/app/layout.tsx`, `src/app/providers.tsx` | A+S |
| ISS-032 | Low | **`facts.ts` mixes concerns** (Date objects, long copy, structural data); `PENDING` is documentation-only and nothing enforces it at runtime. | `src/lib/facts.ts` | A+S |
| ISS-033 | Low | **Track Finder not in the main nav**; reachable only from `/certification`, the dashboard and direct links. | `src/components/site/SiteNav.tsx` (`NAV`) | A+S |

### Dead code and assets

| ID | Sev | Issue | Location | Source |
|---|---|---|---|---|
| ISS-034 | Low | **Unused components** from the old dark-theme design. | `src/components/layout/Navbar.tsx`, `src/components/sections/Hero.tsx`, `src/components/ui/Starfield.tsx` | A+S |
| ISS-035 | Low | **`zod` dependency unused**; validation is hand-rolled. | `package.json` | A+S |
| ISS-036 | Low | **Unused `facts.ts` exports:** `MEMBERSHIP`, `TRIMESTER_DELIVERABLES` (and `PENDING`, documentation-only). | `src/lib/facts.ts` | S |
| ISS-037 | Low | **~21 unreferenced public files:** `auth-side.jpg`, `file/globe/next/vercel/window.svg`, `logo/AIPEA6.png`, `logo/aipea-mark.png`, `logo/aipea-horizontal.png`, and `images/conference/optimized/` `certification-cpd.webp`, `gallery-01.webp`, `hero-banner.webp`, `hero-main.webp`, `leader-noreen.jpg` (removed at client request), `membership-benefits.webp`, `nav-about/certification/events/membership/resources.webp`, `recognition.jpg`. | `public/` | A+S |

### Process / tooling

| ID | Sev | Issue | Location | Source |
|---|---|---|---|---|
| ISS-038 | High | **CI deploys to production without any gate** (no lint, typecheck or build step before `vercel --prod`). | `.github/workflows/deploy.yml` | A+S |
| ISS-039 | Medium | **No tests.** Pure functions (`tallyScores`, `routeDesignation`, `resolveTrack`, `buildPathfinderPayload`, `safeNextPath`, `getAuthErrorMessage`) are easy first targets. | repo-wide | A+S |
| ISS-040 | Low | **`--webpack` pinned in scripts without a recorded reason.** | `package.json` | A |
| ISS-041 | Low | **Default `create-next-app` README.** | `README.md` | A+S |
| ISS-042 | Low | **No analytics, error tracking or uptime monitoring.** | repo-wide | S |

### SEO / platform

| ID | Sev | Issue | Location | Source |
|---|---|---|---|---|
| ISS-043 | Medium | **Single global title/description**; no per-page metadata, canonical URLs, `og:image`, Twitter card or structured data. | `src/app/layout.tsx` | A+S |
| ISS-044 | Medium | **No legal pages** (privacy, terms, refund, cookies) while collecting sign-ups and newsletter consent. Tracked in `PENDING.legalPolicies`. | — | A+S |
| ISS-045 | Low | **No `robots.txt` / `sitemap.xml`.** | `src/app/` | A+S |
| ISS-046 | Low | **No custom `not-found`, `error` or `loading` UI.** | `src/app/` | A+S |

### Accessibility

| ID | Sev | Issue | Location | Source |
|---|---|---|---|---|
| ISS-047 | Low | Homepage contact form labels are not associated with inputs (`htmlFor` / `id` missing). | `src/components/AIPEA.tsx` (`Contact`) | S |
| ISS-048 | Low | Several hover effects use `onMouseEnter`/`onMouseLeave` with no keyboard-focus equivalent. | dashboard, Track Finder, homepage | S |

---

## Resolved or obsolete (from the root `ARCHITECTURE.md` audit)

| Original issue | Why it no longer applies |
|---|---|
| Security depends on Firestore rules and Cloud Functions not in the repo | Firebase was removed (`fdc4668`); there is no backend. Re-applies when a backend is reconnected. |
| Google `signInWithPopup` + `ensureGoogleProfile` can leave a user with no profile → perpetual loading | Google sign-in no longer runs (see ISS-004). |
| `useAuth` shows `new Date()` as join date while `createdAt` is a pending server timestamp | `createdAt` is now an ISO string written synchronously. |
| Track Finder resume ref blocks a retry if saving fails | The "Save my results" button stays visible after a failed resume and calls `handleSave` directly, so a retry is possible. |
| Paid-tier cards link to `#contact`, landing on the non-functional form | They now link to `/about#contact`, a working `mailto:` / LinkedIn panel (see ISS-010). |
| Prospectus PDF not linked from anywhere | Linked from the Track Finder result (`PROSPECTUS_URL`). |
| Membership tier data duplicated in `AIPEA.tsx` (`priceTiers`) | The homepage pricing section was removed; remaining duplication is ISS-021. |
| `AIPEA.tsx` is a 1,261-line monolith with 15 sections | Trimmed to 604 lines / 6 sections (still ISS-029). |

## Documentation inaccuracies in the root `ARCHITECTURE.md`

Recorded so the merge does not carry them forward:

- Says branch `develop` has **54 commits**; it has 75.
- Route table lists **Firebase / Firestore** as the data source for `/sign-in`, `/sign-up`, `/dashboard` and the Track Finder; sections 6.2–6.3, 9 (dependency graph `lib/firebase`), 10 ("Firebase env vars must be configured in Vercel") and 11 describe the removed integration as current.
- Describes the Track Finder as a **2-question quiz** writing to Firestore and triggering a Cloud Function; it is now two profile steps + five scored questions stored locally.
- Lists the homepage as **15 sections** (Marquee, EditorialMoment, PricingSection, Courses, Process, LeadershipSection, PathwayStrip, CTABanner, …); current sections are Hero, PillarStrip, About, CoreValues, EventHighlight, Contact.
- Gives the nav order as Membership, Certification, Events, Resources, About; current order starts with About.
- Says the `sign-up` profile has no organisation; `organisation` is now collected and editable on the dashboard.
