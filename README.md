# Claude Code plugin marketplace setup

This repository is configured to use the [`claude-skills`](https://github.com/alirezarezvani/claude-skills)
plugin marketplace (marketplace name: **`claude-code-skills`**) with a curated set of
plugins force-enabled at **project scope**.

The configuration lives in [`.claude/settings.json`](.claude/settings.json). When a
teammate trusts this repository folder, Claude Code prompts them to add the marketplace
and install the enabled plugins. Until they accept, Claude Code reports each plugin as
"not installed" and shows the `claude plugin install` command to run.

## What's enabled

### Domain bundles

| Plugin | Focus |
| :-- | :-- |
| `engineering-skills` | Core engineering |
| `engineering-advanced-skills` | Advanced-tier engineering |
| `product-skills` | Product |
| `marketing-skills` | Marketing |
| `ra-qm-skills` | Regulatory affairs / quality management |
| `pm-skills` | Project management |
| `c-level-skills` | C-level advisory |
| `business-growth-skills` | Business & growth |
| `finance-skills` | Finance (analyst + SaaS metrics) |

### Individual plugins

| Plugin | Focus |
| :-- | :-- |
| `pw` | Playwright testing toolkit |
| `self-improving-agent` | Auto-memory curation |
| `security-guidance` | Security anti-pattern hook |

## Notes on the source list

The plugin list was adapted from the marketplace's install snippet. Three names in
that snippet no longer match the current marketplace catalog and were resolved as
follows:

- `playwright-pro` → renamed to **`pw`** (same Playwright testing toolkit).
- `skill-security-auditor` → not present; the marketplace's security offering is
  **`security-guidance`**, which is enabled instead.
- `content-creator` → **no equivalent exists** in the current catalog, so it is omitted.
  Marketing/content needs are covered by the `marketing-skills` bundle and related
  plugins (e.g. `landing`, `youtube-full`, `video-content-strategist`).

## Adjusting the set

Edit `enabledPlugins` in [`.claude/settings.json`](.claude/settings.json) to add or
remove plugins. Browse the full catalog (82 plugins) with `/plugin` inside Claude Code
after the `claude-code-skills` marketplace is added, or install ad hoc with:

```shell
/plugin install <plugin-name>@claude-code-skills
```

> **Trust note:** plugins can execute code on your machine. Only enable plugins from
> marketplaces you trust.
