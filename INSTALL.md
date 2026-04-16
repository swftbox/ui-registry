# Installing swftbox composites

## Prerequisites

1. **shadcn initialized in your project**
   ```bash
   npx shadcn@latest init
   ```
2. **Tailwind** (v3 or v4) configured with the shadcn base theme
3. **React 18+**
4. **Path alias** `@/` → `src/` (standard shadcn default — confirm in your `tsconfig.json`)
5. **`@/lib/utils` with `cn()` helper** — shadcn's `init` creates this; do NOT skip it
6. **Peer shadcn atoms installed** — the composites are primitives built on native DOM + `lucide-react`, but you will usually want the standard atoms in your project first:
   ```bash
   npx shadcn@latest add button badge input scroll-area separator sheet dialog
   ```

## Required CSS vars + Tailwind extensions

Before installing, copy the CSS variables and Tailwind config from the strict-linear-ui reference into your host app:

- CSS vars: `file:///Users/aabsih/.claude/skills/strict-linear-ui/references/globals.css`
- Tailwind: must include `shadow-linear-card` and `border-crisp` utilities (see strict-linear-ui `references/tailwind.config.ts`)

Without these tokens the composites will render but look unstyled (missing shadows, sidebar bg, etc.).

## Install commands

The registry is currently a **local filesystem registry**. Consume each item by full path:

```bash
# Install individual composites
npx shadcn@latest add file:///Users/aabsih/ultra/projects/swftbox-registry/registry/page-shell.json
npx shadcn@latest add file:///Users/aabsih/ultra/projects/swftbox-registry/registry/page-header.json
npx shadcn@latest add file:///Users/aabsih/ultra/projects/swftbox-registry/registry/filter-toolbar.json
npx shadcn@latest add file:///Users/aabsih/ultra/projects/swftbox-registry/registry/detail-panel.json
npx shadcn@latest add file:///Users/aabsih/ultra/projects/swftbox-registry/registry/settings-layout.json
```

### Proof install (one composite)

```bash
cd <your-swftbox-project>
npx shadcn@latest add file:///Users/aabsih/ultra/projects/swftbox-registry/registry/page-shell.json
```

This writes `src/components/ui/page-shell.tsx` with exports `PageShell`, `PageShell.Sidebar`, `PageShell.Content`.

Sanity check:

```tsx
import { PageShell } from "@/components/ui/page-shell"

export default function App() {
  return (
    <PageShell>
      <PageShell.Sidebar>nav</PageShell.Sidebar>
      <PageShell.Content>content</PageShell.Content>
    </PageShell>
  )
}
```

Note: `settings-layout` writes TWO files (`settings-section.tsx` + `settings-layout.tsx`) because SettingsLayout wraps the atomic primitives in a consistent `SettingsLayout.*` import surface.

## TODO — Real hosting

The filesystem approach works per-developer but breaks for CI and for teammates without this exact repo path. Options:

- **GitHub Pages (recommended)** — publish `registry/` to a `gh-pages` branch of a swftbox public/private repo. Consumer URL becomes `https://swftbox.github.io/ui-registry/page-shell.json`. One-time DNS setup if we want `registry.swftbox.com`.
- **S3 + CloudFront** — host `registry/*.json` as static objects behind CDN. Best if we want signed URLs / private reads.
- **Private npm registry** — wrap the registry in a package and publish to GitHub Packages. Higher friction, not worth it for shadcn items.

Pick GitHub Pages unless there's a reason to gate access. Update the `homepage` field in `registry.json` and the install URLs in this file once hosted.

## Troubleshooting

- **`ECONNREFUSED` on install** — shadcn expects an absolute `file:///` URL, not a relative path. Use the full `/Users/...` path.
- **`Cannot find module '@/lib/utils'`** — the host app didn't run `npx shadcn init`, or the `@/` alias isn't configured. Verify `tsconfig.json` `paths` and `components.json` `aliases`.
- **Shadows / sidebar bg look wrong** — CSS vars missing. Copy `globals.css` from the strict-linear-ui reference (see above).
- **Icon button has no border** — `shadow-linear-card` (or the inline `shadow-[0_0_0_0.5px_hsl(var(--border))]`) needs `--border` defined.
