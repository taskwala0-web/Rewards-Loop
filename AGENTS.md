# AGENTS.md — TaskWala Project Rules

These rules are mandatory for every human or AI contributor working in this repository.

## 1. Tech Stack: 100% Vanilla — No Build Step
- Keep this project **100% vanilla HTML, CSS, and ES Module JavaScript**.
- **NEVER** migrate to React, Next.js, Tailwind, Vite, or introduce any build step, bundler, or framework.
- The site is deployed **directly on GitHub Pages** from static files; it must keep working by opening/serving the files as-is.
- **Existing exception:** `admin.html` already uses the Tailwind CDN (`https://cdn.tailwindcss.com`). This is allowed strictly inside `admin.html` — do not rewrite `admin.html` styling, and do not add Tailwind to any other file.

## 2. Protected Core Files
- Protect these core files: `index.html`, `admin.html`, `supabase.js`, `manifest.json`, `sw.js`.
- Do not edit, rewrite, rename, or remove them without explicit permission from the project owner.

## 3. Light UI Theme Only
- Maintain the clean Light UI theme:
  - Background: `#F8F7F2`
  - Primary: `#7357D8`
  - Accent: `#FFD84D`
- **Never** switch to dark mode unless explicitly asked.

## 4. Preserve Existing Contracts
- **Never rename or remove** existing DOM IDs, Supabase table/column names, or working inline `onclick` handlers without asking first.
- Inline handlers depend on globally exposed functions (e.g. `window.foo = ...` inside module scripts); keep those global bindings intact.

## 5. Secrets & Keys
- **NEVER** put Supabase `service_role` keys or any other secrets in frontend files.
- Only the public `anon` key is allowed in client-side code.

## 6. Verify Before Finishing
- After **any** JavaScript edit, verify syntax before finishing (e.g. extract inline `<script type="module">` blocks and run `node --check`, or an equivalent parser check).
