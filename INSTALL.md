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

The registry is hosted on GitHub Pages at https://swftbox.github.io/ui-registry/. Consume each item by its public URL:

```bash
# Install individual composites
npx shadcn@latest add https://swftbox.github.io/ui-registry/registry/page-shell.json
npx shadcn@latest add https://swftbox.github.io/ui-registry/registry/page-header.json
npx shadcn@latest add https://swftbox.github.io/ui-registry/registry/filter-toolbar.json
npx shadcn@latest add https://swftbox.github.io/ui-registry/registry/detail-panel.json
npx shadcn@latest add https://swftbox.github.io/ui-registry/registry/settings-layout.json
```

Root manifest (lists all items):
```
https://swftbox.github.io/ui-registry/registry.json
```

Discovery page with copy-pasteable commands:
```
https://swftbox.github.io/ui-registry/
```

### Proof install (one composite)

```bash
cd <your-swftbox-project>
npx shadcn@latest add https://swftbox.github.io/ui-registry/registry/page-shell.json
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

## Hosting

Hosted via GitHub Pages from `main` branch root of [`swftbox/ui-registry`](https://github.com/swftbox/ui-registry). Serving origin: `https://swftbox.github.io/ui-registry/`.

Future option: custom domain (`registry.swftbox.com`) via a one-time CNAME + `CNAME` file at repo root.

## Troubleshooting

- **404 on install** — Pages propagation takes 1-5 min after a push. Verify `curl -I https://swftbox.github.io/ui-registry/registry/page-shell.json` returns `200`.
- **`Cannot find module '@/lib/utils'`** — the host app didn't run `npx shadcn init`, or the `@/` alias isn't configured. Verify `tsconfig.json` `paths` and `components.json` `aliases`.
- **Shadows / sidebar bg look wrong** — CSS vars missing. Copy `globals.css` from the strict-linear-ui reference (see above).
- **Icon button has no border** — `shadow-linear-card` (or the inline `shadow-[0_0_0_0.5px_hsl(var(--border))]`) needs `--border` defined.
