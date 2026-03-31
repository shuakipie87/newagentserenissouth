# Rhemson QA Automation - Agent Memory

## Project: EvalsToGo

### Architecture
- React + TypeScript + Vite SPA with Supabase backend
- Multi-tenant: URL pattern `/:businessSlug/:variationId`
- Dev server on port 3000 (Vite config)
- Entry point: `index.tsx` with `BrowserRouter`
- Routes: `/admin/*` -> AdminDashboard, `/:businessSlug/:variationId` -> ConfiguredApp, `/` -> ConfiguredApp
- Admin auth: sessionStorage key `evalstogo_admin` with `{ts, username}`, 24h expiry

### App Flow (Hardcoded Fallback - no profile_id)
1. LANGUAGE_SELECT -> 2. LANDING -> 3. ASSESSMENT -> 4. ANALYZING (3s transition) -> 5. RESULTS -> 6. THANK_YOU
- Language selection: English/Spanish buttons
- Landing: disclaimer checkbox required before Start button enabled
- Assessment: SELECT_AREAS -> PRIORITY (if 2 areas) -> [per-area: PAIN slider + 2 deep dives + DURATION] -> LIMITATION -> GOAL
- Contact form on Results page: name, email, phone, email/call checkboxes, marketing opt-in

### App Flow (Dynamic Profile - profile_id present)
- Uses `DynamicFlowEngine` component
- data-testid attributes: `flow-progress-bar`, `flow-back-button`, `multi-select-option-{slug}`, `multi-select-next`, `single-select-option-{slug}`, `slider-input`, `slider-value-display`, `slider-next`

### Admin Dashboard
- Login at `/admin` route
- Login: username + password -> Supabase `admin_users` table
- Sidebar tabs: Summary, Responses, Completed Reports, [Tables], Profiles, Config
- Profiles tab shows `AdminProfileEditor` with sub-tabs: general, categories, steps, translations, clients

### Test Infrastructure
- Playwright config at project root: `playwright.config.ts`
- Tests in `tests/` directory
- Page objects in `tests/page-objects/`
- Fixtures in `tests/fixtures/`
- Old test file `tests/e2e.spec.ts` exists (basic placeholder, used port 3001)

### Key Selectors
- Body area buttons: role button with area text (e.g., "Neck & Upper Back")
- Pain slider: `input[type="range"]` with min=1, max=10
- Contact form: `input[name="name"]`, `input[type="email"]`, `input[type="tel"]`
- Admin login: `input[placeholder="admin"]`, `input[type="password"]`
- Disclaimer: `input[type="checkbox"]` on landing page

---

## Project: YouTube Library (semantic-search-youtube)

### Test Infrastructure
- Playwright config: `playwright.config.ts` at project root
- Tests in `tests/e2e/` directory, naming: `pkg{N}-{feature}.spec.ts` or `phase{N}-{feature}.spec.ts`
- Test fixtures in `tests/fixtures/`
- Auth helpers: `tests/e2e/helpers/run_auth.py` (create/delete users, login, set role)
- Pipeline helpers: `tests/e2e/helpers/run_pipeline.py` (video CRUD, ingestion)
- 3 Playwright projects: `supabase-api`, `fastapi` (localhost:8000), `browser` (localhost:5173)
- All match `pkg\d+` pattern, so pkg test files run under all 3 project contexts
- Tests use `execSync` to call Python helper scripts for auth setup/teardown

### Test Patterns (Established)
- Group tests with `test.describe` by numbered groups (Group 1: files, Group 2: SQL, etc.)
- File existence checks: `fs.existsSync` with `path.join(ROOT, relativePath)`
- SQL validation: read file, `expect(sql).toContain(...)` for schema elements
- Code content validation: read Python/TS files, verify functions/classes/imports exist
- API auth tests: verify 401 without token, 403 for regular user
- API functional tests: create admin+regular users in `beforeAll`, cleanup in `afterAll`
- Admin auth pattern: `runAuth('create_test_user', ...)` then `runAuth('set_user_role', { role: 'admin' })`
- Multipart upload: `request.post(url, { multipart: { files: { name, mimeType, buffer } } })`

### Coverage (Pkg22 completed)
- Pkg22: quarantine.spec.ts — 10 groups, ~55 tests covering files, SQL, models, router, services, wiring, auth, API lifecycle, frontend, source profile
