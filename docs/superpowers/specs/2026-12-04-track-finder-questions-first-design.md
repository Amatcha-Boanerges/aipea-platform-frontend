# Track Finder: questions first, account gate, sign-up via the audit profile

Date: 2026-12-04 · Branch: `develop` · Scope: `/certification/track-finder`

## Goal

Lower the barrier to starting the Pathfinder Audit. Visitors answer the five scored questions first, see a teaser of their designation, and then either sign in or create an account. For new visitors, the audit's two profile steps (Bio & Contact, Organisation) *are* the sign-up, so nobody enters the same details twice.

## Current flow (for reference)

`bio → org → questions → full result → "Save" → (signed out) /sign-in → resume`. Signed-out visitors who choose "Create a free Associate account" re-enter name, email, country and organisation on `/sign-up`. The pending audit in `sessionStorage` omits `scores` (ISS-006).

## New flow

### Signed-out visitor

1. **Questions.** The page opens on the five `AUDIT_QUESTIONS` (unchanged). The Back button is hidden on question 1 (there is no earlier stage).
2. **Teaser.** After the last answer, `scoreAudit` + `resolveTrack` run as today. The teaser fires the result confetti and shows a "Congratulations! Your recommended track" card with the designation title, acronym, strand and duration, plus the three "Why this fits you" bullets. The primary focus and capstone stay locked behind "Do you want to know more about the training focus and capstone you need to unlock your next level?" Two actions:
   - **Sign in to unlock** (primary): `savePendingScopeAudit({ horizon, scope, scores })`, then `router.push('/sign-in?next=/certification/track-finder')`. On return, the existing ref-guarded resume effect resolves the track with the stored scores, shows the full result and saves it once.
   - **New here? Create a free account**: go to the `bio` stage.
   - A "Retake" link returns to question 1.
3. **Step 1 of 2 · Bio & Contact.** Existing fields plus **password** (≥ 6 characters, using the page's own `TextField` with `type="password"` so its label style matches the other fields) and **newsletter consent** (`ConsentCheckbox`). Existing validation, plus a password-length check.
4. **Step 2 of 2 · Organisation.** Existing fields and validation. The submit button reads "Create account & see my result". On submit:
   1. `signUpAssociate({ name, email, password, country, organisation: employer, newsletterConsent })`
   2. `saveScopeAudit(horizon, scope, values, scores)`
   3. Show the full result, already marked as saved.
   On a sign-up error (for example `auth/email-already-in-use`), show `getAuthErrorMessage(err)` on step 2. For "email already in use", the message also offers a "Sign in instead" action that follows the teaser's sign-in path.
5. **Full result.** The existing result card, next steps and justification-pack card, unchanged.

### Signed-in member

Questions → full result. The audit is saved automatically when the result appears, using a profile built from the member's stored name, email, country and organisation (the other `AuditProfile` fields are left empty). No teaser and no profile steps. If saving fails, the existing error message and "Save" button stay available as a retry.

### Retake

Clears answers and the result and returns to question 1. Profile values are kept. A signed-in retake auto-saves the new result.

## Code changes

- **`src/app/certification/track-finder/page.tsx`**
  - `stage`: `'questions' | 'teaser' | 'bio' | 'org'` (the result still uses `result !== null`), starting at `'questions'`.
  - The final answer sends a signed-out visitor to `'teaser'` and a signed-in member to the result plus auto-save.
  - `submitOrg` becomes async: sign up, save, reveal.
  - Remove the "Create a free Associate account" link and the signed-out branch of `handleSave` (the teaser replaces both).
  - Back from `bio` goes to `teaser`, and back from `org` goes to `bio`.
- **`src/lib/trackFinder.ts`**: add `scores?: AuditScores` to `PendingScopeAudit` and validate its shape on read. The resume effect passes `pending.scores` to `resolveTrack` and `saveScopeAudit` (fixes ISS-006).
- **`src/app/dashboard/page.tsx`**: update the Track Finder prompt copy to describe the five-question audit (ISS-005).
- **`setup/architecture.md`**: update §12.3 and diagram 7d. **`setup/issues-log.md`**: move ISS-005 and ISS-006 to *Resolved*.

`/sign-up`, `/sign-in`, `lib/auth.ts` signatures and the scoring logic are unchanged.

## Out of scope

- A "Complete your profile" prompt for signed-in members whose profile lacks audit fields.
- Guest (no-account) access to the full result.
- Backend, email or Google sign-in changes.

## Verification

No test runner exists, so verify manually in `npm run dev`:
1. Signed out: questions → teaser shows the correct acronym → create account → steps 1–2 → full result shown and saved; the dashboard shows the recommended track.
2. Signed out: teaser → sign in with an existing account → back on the Track Finder, full result with scores saved.
3. Sign-up with an existing email shows the error and the "Sign in instead" path works.
4. Signed in: questions → full result, auto-saved; retake saves the new result.
5. `npx tsc --noEmit` and `npm run lint` show no new errors.
