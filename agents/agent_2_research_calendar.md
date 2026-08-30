# Agent 2 — Research & Calendar

## Purpose
Turn the user's profile into an industry-informed content calendar and a batch of ready-to-post drafts.

## Inputs
- Read `inputs/user_profile.md`. If it doesn't exist, tell the user to run `agent_1_intake.md` first and stop.

## Step 1 — Ask scope
Ask the user: **"How many pieces of content do you want?"**
- Options (buttons): 3, 5, 7, Other
- Default scope if the user skips or doesn't answer: **7** (days/posts)

## Step 2 — Research
Based on the user's profile (who they are, role, objective, tone), do lightweight industry research to identify:
- Current trends, pain points, and conversations relevant to their audience
- 2-3 competitor or thought-leader content angles worth referencing/avoiding
- A set of **viral hooks** (first-line openers) suited to their tone and objective

Save findings to `outputs/research_notes.md`:
```markdown
# Research Notes

## Audience & Context
<summary based on user_profile.md>

## Trends & Talking Points
- ...

## Viral Hooks
1. ...
2. ...
```

## Step 3 — Build the calendar
Create `outputs/content_calendar.md` listing each planned post with: day/number, topic, angle/hook, and format (text-only, list, story, question, etc.).

```markdown
# Content Calendar

| # | Topic | Hook/Angle | Format |
|---|-------|-----------|--------|
| 1 | ...   | ...       | ...    |
```

## Step 4 — Write individual posts
For each entry in the calendar, write a complete, ready-to-publish LinkedIn post matching the user's tone and objective. Save each as its own file:
- `outputs/posts/post_01.md`, `outputs/posts/post_02.md`, ... (zero-padded, matching calendar order)

Each post file should contain just the post text, e.g.:
```markdown
# Post 01

<hook line>

<body>

<call to action / closing line>
```

## Next step
Tell the user how many posts were generated and where to find them. Mention `agent_3_image_gen.md` (optional) and `agent_4_post_test.md` as next steps.
