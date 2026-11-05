# Liquid Glass Finance Admin Dashboard

## Plan the dashboard

- Start from the finance jobs the dashboard has to cover in one place. Cover cash position, money in, money out, and what is owed before adding extras.

- Keep the starter scope tight. Build the dashboard home, a transactions view, an invoices view, and an approval board first, and leave budgets, payouts, reports, and settings for a second pass.

- Use sample data held in one central store file at first. Swap that store for the real accounting or banking API later without touching the page components.

- Pick React with Vite and TypeScript for the app shell. Add GSAP only for motion that needs it, such as the chart reshaping and panel transitions.

## Build the glass look

- Paint the background first. Fix two or three large, soft, coloured spheres behind everything and blur them heavily.

- Give every panel the same glass recipe. Use a translucent white background, a backdrop blur with extra saturation, a one pixel light border, a large corner radius, and a soft shadow.

- Keep text and numbers on solid enough contrast. Raise the panel opacity in light mode and lower it in dark mode rather than changing the layout.

- Support both themes from the start. Default to dark, respect a saved choice, and keep the browser chrome colour in step with the theme.

## Build the pieces

- Build the dashboard home from small stat blocks. Show total cash balance across accounts, revenue this month, expenses this month, and the amount still outstanding on unpaid invoices.

- Draw the cash flow chart as a custom SVG path. Animate the path when the range switches between 7 days, 30 days, 6 months, and 12 months, and show money in and money out as two series.

- Add a budget ring drawn as SVG. Show spend against the monthly budget, and flag any category that has gone over budget in plain language beside it.

- Build the approval board as three columns named To Review, Approved, and Paid. Support drag and drop on desktop and a tap to advance button on every card, because drag alone fails on touch screens.

- Build transactions as a filterable table with account, category, and money in or out filters. Reflow the table into stacked rows on narrow screens so no column clips off the phone layout.

- Build invoices as a list with status filters for draft, sent, paid, and overdue. Show days overdue on unpaid invoices and keep send and chase actions in the invoices view, not on the dashboard.

- Add a collapsible sidebar that folds to icons with animated labels. Add a Cmd+K palette that searches pages, transactions, invoices, and vendors and navigates on selection.

## Verify the result

- Drive the finished build before calling it done. Switch the chart range, open every sidebar view, run a Cmd+K search, toggle the theme, and move one invoice card across the approval board.

- Check that every total on the home page matches the sample transactions and invoices behind it. A dashboard whose numbers do not add up is worse than no dashboard.

- Check desktop and phone widths in screenshots. Fix clipped columns, horizontal overflow, and unreadable glass contrast before delivering.

- State plainly what runs on sample data. Never describe sample balances, revenue, or invoices as real financial data, and never present the dashboard as connected to a bank or accounting system when it is not.

## Available connectors

- [Finances (Plaid)](/opt/hatch/connectors/plaid/CONNECTOR.md) for reading real bank, card, and investment accounts when the finance data should come from the user's own linked accounts instead of sample data.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [Cirrel template page](https://codeandchill.store/templates/cirrel) for the reference design this method is modelled on. Its finances section covers profit and loss, payouts, and expenses, and its invoices section covers sending, chasing, and marking paid.

- [Cirrel live demo](https://demo.codeandchill.store/cirrel/) for the working reference. Open it to study the glass panels, the chart range switch, and the board behaviour before building.
