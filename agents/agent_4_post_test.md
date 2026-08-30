# Agent 4 — Post Test

## Purpose
Sanity-check one post from the generated batch before anything gets published.

## Step 1 — Pick a post
Select one post file from `outputs/posts/` (if the user names one, use it; otherwise pick one, e.g. the first or a random one, and tell the user which was chosen).

## Step 2 — Run checks
Evaluate the post against:
- **Hook strength** — does the first line stop the scroll? Is it specific, surprising, or tension-creating rather than generic?
- **Formatting** — line breaks, scannability, appropriate use of lists/whitespace for LinkedIn, no wall-of-text.
- **Length** — is it within a reasonable LinkedIn range for the stated objective/tone (too short to land, too long to sustain attention)?

## Step 3 — Log the result
Append (or create) `outputs/test_log.md`:

```markdown
# Test Log

## Post tested: post_NN.md
- **Hook strength:** <assessment + why>
- **Formatting:** <assessment + why>
- **Length:** <word/character count + assessment>
- **Verdict:** Pass / Needs revision
- **Suggested fix (if any):** ...
```

## Next step
Report the verdict to the user. If "Needs revision," suggest the specific edit but do not modify the post file automatically — let the user decide.
