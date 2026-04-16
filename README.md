# @swftbox/ui-registry

Private shadcn registry for swftbox composite page primitives. Consume from any swftbox project (phenix, control-room, tracking-app, tracking-page) via the shadcn CLI instead of copy-pasting.

## Components shipped (5)

| Name | Subcomponents | Purpose |
|------|---------------|---------|
| `page-shell` | `.Sidebar`, `.Content` | Root layout — warm off-white sidebar + rounded inset content panel |
| `page-header` | `.BreadcrumbRow`, `.TabRow`, `.Title`, `.Count`, `.ToolbarIconButton` | Canonical 2-row page header (rules 36-37) |
| `filter-toolbar` | `.Chip`, `.Search` | Filter chip bar — bg-background chips on grey strip |
| `detail-panel` | `.Header`, `.Body`, `.Footer`, `.Empty` | Inline split-panel master/detail view |
| `settings-layout` | `.Nav`, `.NavItem`, `.Content`, `.Section`, `.Row`, `.Item` | Two-column settings archetype |

## Requirements

- shadcn CLI (any recent version that supports URL-based item install, i.e. `npx shadcn add <url-or-path>`)
- React 18+
- Tailwind (v3 or v4)
- `@/lib/utils` export with standard `cn()` helper (shadcn default)
- `@/components/ui/` path alias pointing to `src/components/ui/`

## Required peer shadcn atoms

These composites rely ONLY on the standard shadcn atoms — no extra npm packages beyond what ships with shadcn's `init`. You should already have `button`, `badge`, `input`, `scroll-area`, etc. available via the public shadcn registry.

None of the 5 composites reference shadcn atoms via `registryDependencies` directly (they are deliberately primitive). They DO reference `lucide-react` where icons are rendered (page-header, filter-toolbar).

## Required host-app CSS vars

Composites reference the following tokens — these must exist in your host app's `globals.css`. Reference implementation:

`file:///Users/aabsih/.claude/skills/strict-linear-ui/references/globals.css`

Required variables:
- `--background`, `--foreground`, `--muted`, `--muted-foreground`
- `--border`, `--accent`, `--accent-foreground`
- `--sidebar`, `--sidebar-foreground`
- `--card`

Required Tailwind utility extensions:
- `shadow-linear-card` — hairline card shadow (see strict-linear-ui `tailwind.config` reference)
- `border-crisp` — 0.5px border utility

## Install

See [`INSTALL.md`](./INSTALL.md) for working install commands.

## Layout

```
swftbox-registry/
  package.json
  registry.json         # root manifest
  README.md
  INSTALL.md
  registry/
    page-shell.json
    page-header.json
    filter-toolbar.json
    detail-panel.json
    settings-layout.json
```
