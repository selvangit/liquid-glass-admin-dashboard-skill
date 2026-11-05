# Liquid Glass Admin Dashboard

## Plan the dashboard

- Start from the shop jobs the dashboard has to cover in one place. Cover orders, stock, money, and customer messages before adding extras.

- Keep the starter scope tight. Build the dashboard home, an orders view, a products view, and a packing board first, and leave analytics, invoices, discounts, and inboxes for a second pass.

- Use sample data held in one central store file at first. Swap that store for the real shop API later without touching the page components.

- Pick React with Vite and TypeScript for the app shell. Add GSAP only for motion that needs it, such as the chart reshaping and panel transitions.

## Build the glass look

- Paint the background first. Fix two or three large, soft, coloured spheres behind everything and blur them heavily.

- Give every panel the same glass recipe. Use a translucent white background, a backdrop blur with extra saturation, a one pixel light border, a large corner radius, and a soft shadow.

- Keep text and numbers on solid enough contrast. Raise the panel opacity in light mode and lower it in dark mode rather than changing the layout.

- Support both themes from the start. Default to dark, respect a saved choice, and keep the browser chrome colour in step with the theme.

## Build the pieces

- Build the dashboard home from small stat blocks. Show today's sales, a monthly goal ring drawn as SVG, a live visitors count, the packing queue, low stock items, and best sellers.

- Draw the sales chart as a custom SVG path. Animate the path when the range switches between 7 days, 30 days, 6 months, and 12 months, and update the total and axis labels with it.

- Build the packing board as three columns named To Pack, Packed, and Shipped. Support drag and drop on desktop and a tap to advance button on every card, because drag alone fails on touch screens.

- Build orders as a filterable table with status filters. Reflow the table into stacked rows on narrow screens so no column clips off the phone layout.

- Build products as a catalog list with stock levels and a low stock flag. Keep restock actions in the products view, not on the dashboard.

- Add a collapsible sidebar that folds to icons with animated labels. Add a Cmd+K palette that searches pages, orders, and products and navigates on selection.

## Verify the result

- Drive the finished build before calling it done. Switch the chart range, open every sidebar view, run a Cmd+K search, toggle the theme, and move one order card across the packing board.

- Check desktop and phone widths in screenshots. Fix clipped columns, horizontal overflow, and unreadable glass contrast before delivering.

- State plainly what runs on sample data. Never describe sample orders, sales, or visitors as real shop data.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [Cirrel template page](https://codeandchill.store/templates/cirrel) for the reference design this method is modelled on. Read its feature list and file layout before starting a close clone, and check the current price there because it can change.

- [Cirrel live demo](https://demo.codeandchill.store/cirrel/) for the working reference. Open it to study the glass panels, the chart range switch, and the packing board behaviour before building.
