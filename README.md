![GitHub stars](https://img.shields.io/github/stars/selvangit/liquid-glass-admin-dashboard-skill?style=flat)

# Liquid Glass Finance Admin Dashboard

**A Claude skill that builds a finance admin dashboard in iPhone-style liquid glass** — translucent panels, backdrop blur, and soft light, wrapped around real finance workflows: cash position, invoices, transactions, and approvals.

<!-- SCREENSHOT PLACEHOLDER: add one screenshot of the built dashboard here (desktop + phone layout). This is a visual skill — the screenshot is the pitch. Use the skill's sample data and label it illustrative. -->

## What it builds

- **The glass recipe** — translucent panels, backdrop blur and saturation, soft coloured background spheres, light and dark themes
- **Dashboard pieces** — total cash balance, revenue and expenses this month, outstanding invoices, an animated cash-flow chart (7D / 30D / 6M / 12M, money in vs money out), and a monthly budget ring
- **Transactions** — with account and category filters
- **Invoices** — draft / sent / paid / overdue status, plus an **approval board** (To Review → Approved → Paid) with drag-and-drop and tap-to-advance
- **Navigation** — collapsible icon sidebar and a Cmd+K command palette
- **Verification pass** — checks the home-page totals against the data behind them, on desktop and phone layouts

## Use it

```bash
git clone https://github.com/selvangit/liquid-glass-admin-dashboard-skill.git
cp -r liquid-glass-admin-dashboard-skill ~/.claude/skills/liquid-glass-admin-dashboard
```

Then ask your agent to build a finance admin dashboard. The full method lives in `SKILL.md`.

## Related

- [Apple TV Title Finance](https://github.com/selvangit/apple-tv-title-finance-skill) — the same glass system applied to streaming-title finance: assets, vendor and talent payments, accruals, amortization, LRF, month-end close
- Original template reference: [Cirrel by Code & Chill](https://codeandchill.store/templates/cirrel) · [live demo](https://demo.codeandchill.store/cirrel/)

## More by Selvan

- [TokenWise](https://github.com/selvangit/tokenwise) — get more real work out of every Claude usage limit
- [Playbook Forge](https://github.com/selvangit/playbook-forge-skill) — turn recurring jobs into playbooks for one agent
- [Trip Value Planner](https://github.com/selvangit/trip-value-planner-skill) — plan trips on total value, not headline price
- Writing: [Selvan on AI](https://selvan1p.substack.com) — a daily AI newsletter

## License

MIT (license file to be added — see metadata sheet)
