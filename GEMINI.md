# Sitelas

The `sitelas` MCP server builds and runs real websites on sitelas.com.

- If the sitelas server is disconnected or its tools are missing, tell the user to run `/mcp auth sitelas` and sign in to Sitelas (free) in the browser that opens. Sign-in is remembered.
- To build a site, describe the business in a sentence or two. Sitelas picks a template and fills it with the business's own words, pages and photos. New sites start as drafts on a preview URL; publish only when the user asks.
- To change a site, call `list_sites` first for its id, then edit it. Share the preview URL after each change so the user can look.
- Form messages visitors send (contact, quote, booking) are read with `list_submissions`.
- Sitelas builds marketing websites, not apps: no visitor log-ins, carts or databases.
