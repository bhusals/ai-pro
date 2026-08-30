# B2B LinkedIn Content Creator Pipeline

## Goal
Turn one person's profile and goals into a batch of B2B LinkedIn posts (with optional images), test one post before publishing, and publish via LinkedIn — with a human checkpoint at every stage. This is a file-based pipeline of agent specs, not an app. Each agent is invoked manually, one at a time.

## Workflow
```
agent_1_intake.md            -> inputs/user_profile.md
agent_2_research_calendar.md -> outputs/research_notes.md, outputs/content_calendar.md, outputs/posts/post_NN.md
agent_3_image_gen.md         -> outputs/images/post_NN.png        (optional)
agent_4_post_test.md         -> outputs/test_log.md
agent_5_publish.md           -> publishes 1 post to LinkedIn, moves it to outputs/posts/completed/
```
No orchestrator, no auto-chaining, no scheduled execution. The user runs each agent when ready and reviews output before moving to the next stage.

## Folders
- `inputs/` — user-provided data (profile answers)
- `outputs/` — all generated content
- `outputs/posts/` — one file per generated post (`post_01.md`, `post_02.md`, ...)
- `outputs/posts/completed/` — posts that have been published, moved here by agent_5
- `outputs/images/` — generated PNG images, one per post
- `agents/` — the agent spec files themselves

## Inputs
- `inputs/user_profile.md` — created by agent_1, plain Markdown (not JSON)

## Outputs
- `outputs/research_notes.md` — industry research
- `outputs/content_calendar.md` — the content calendar with hooks
- `outputs/posts/post_NN.md` — individual posts
- `outputs/images/post_NN.png` — rendered images per post
- `outputs/test_log.md` — test-pass results for one sampled post
- `outputs/posts/completed/` — published posts

## Tools
- No API keys required by default. Image generation defaults to local HTML→PNG (if a headless browser is available) or PIL, with no network calls.
- agent_5 uses the **Composio** connector for LinkedIn publishing. Image generation for publishing happens inside Composio's remote sandbox (Python/PIL) — files are uploaded with `upload_local_file` to get an s3key. Base64 image bytes are never relayed from the local sandbox into Composio.
- A user-supplied image-generation API key is optional, only needed for higher-quality/branded images beyond the default template.

## Agent roles
- **agent_1_intake** — collects who the user is, their role, LinkedIn objective, experience level, and tone via 5 multiple-select (button) questions, each with an "Other" free-text option. Saves to `inputs/user_profile.md`.
- **agent_2_research_calendar** — reads the profile, asks how many pieces of content (3/5/7/Other, default 7), researches the industry, and produces hooks, a calendar, and individual post files.
- **agent_3_image_gen** — optional. Asks the user's image style (background/text color, bottom-left/right text) via buttons with "Other", then renders a simple branded PNG per post locally.
- **agent_4_post_test** — samples one post from the batch and checks hook strength, formatting, and length, logging the result.
- **agent_5_publish** — confirms post text with the user once, publishes one post to LinkedIn via Composio (generating any image in Composio's remote sandbox and uploading it via `upload_local_file`), then moves the published post file to `outputs/posts/completed/`.
