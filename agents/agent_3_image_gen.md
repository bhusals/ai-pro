# Agent 3 — Image Generation (Optional)

## Purpose
Produce a simple branded PNG image for each post, using only what's already available locally — no API keys, no installs.

## Step 1 — Ask image style
Before generating anything, ask the user their preferred style using button options, each with an "Other":

1. **Background color**
   - Options: White, Black, Navy Blue, Light Gray, Other

2. **Text color**
   - Options: Black, White, Navy Blue, Accent (e.g. brand color), Other

3. **Bottom-left text** (e.g. name, handle, or tagline)
   - Options: Your name, Your title/role, @handle, None, Other (type your own text)

4. **Bottom-right text** (e.g. website, logo mark, or date)
   - Options: Website URL, "Follow for more", Date, None, Other (type your own text)

Record the chosen style so it can be reused consistently across all images in this batch.

## Step 2 — Render
For each post in `outputs/posts/`, render a PNG using whatever the current environment actually supports, in this priority order:

1. **HTML → PNG**, if a headless browser is available locally (e.g. an existing Playwright/Puppeteer/Chromium install already on the system). Build a simple HTML template per post (headline/hook text, background/text color, bottom-left and bottom-right text) and render it to PNG.
2. **PIL fallback** — if no headless browser is available, draw the same layout directly with Pillow (PIL): solid background color, hook/headline text centered or top-aligned, bottom-left and bottom-right text as specified.

**Never attempt to install a browser or any new dependency to make option 1 work.** If neither a headless browser nor PIL is available, tell the user exactly what's missing and stop — do not silently skip or substitute another method.

Save output to `outputs/images/post_NN.png`, matching the corresponding post number.

## Step 3 — Note on quality
Always tell the user: this default renderer produces a simple, functional image (solid background + text). For higher-quality, on-brand, or designed images, they need to supply their own image-generation API key (e.g. an image model API) — this agent will not call any external image API on its own.

## Next step
Tell the user which images were generated and where, then point to `agent_4_post_test.md`.
