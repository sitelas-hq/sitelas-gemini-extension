# Sitelas for Gemini CLI

Build, edit and publish real websites from [Gemini CLI](https://github.com/google-gemini/gemini-cli).
[Sitelas](https://sitelas.com) is the website builder for AI agents: describe a
site, review it on a preview link, publish it on your own address.

```bash
gemini extensions install https://github.com/sitelas-hq/sitelas-gemini-extension
```

Sign in to Sitelas (free) once. Start `gemini`, then type:

```
/mcp auth sitelas
```

Your browser opens the Sitelas sign-in; approve access and go back to the terminal. Until you do, `/mcp` lists sitelas as disconnected, which is expected.

Then ask Gemini, for example:

> Make a one-page site for Rosa's Bakery in Austin, warm and hand-made, with opening hours Tue–Sun 7–3 and a contact form.

## What it can do

- Create a site from a template, then change copy, pages, sections, images, theme and SEO
- Collections (services, menu, team, projects) and their items
- Publish, unpublish and undo; custom domains on Pro
- Read the contact, quote and booking requests visitors send

This extension connects Gemini CLI to the Sitelas MCP server at
`https://sitelas.com/api/mcp`. The same server works in Claude, ChatGPT, Cursor
and VS Code: see [sitelas.com/docs/agents](https://sitelas.com/docs/agents).

MIT licensed.
