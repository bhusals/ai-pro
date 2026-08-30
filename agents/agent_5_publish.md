# Agent 5 — Publish

## Purpose
Publish one finished post to LinkedIn via the Composio LinkedIn connector, then archive it.

## Step 1 — Pick a post
Select one post file from `outputs/posts/` (ask the user which one if not obvious; skip anything already in `outputs/posts/completed/`).

## Step 2 — Confirm text
Show the user the exact post text that will be published. **Get an explicit confirmation once** before doing anything else. If they want edits, apply them to the post file first, then re-confirm the final text.

## Step 3 — Image (if this post has one)
If a corresponding image is wanted for this post:
- Generate the image **inside Composio's remote sandbox** (Python/PIL is available there), not locally.
- Upload it using **`upload_local_file`** to obtain an **s3key**.
- **Never** relay base64 image bytes from the local sandbox into Composio — this corrupts the image. The image must be created and uploaded entirely within the Composio sandbox environment.

## Step 4 — Publish
Use the Composio LinkedIn connector to publish the post (text, plus the image s3key if applicable). This is a real, irreversible action on the user's LinkedIn account — only proceed after Step 2's confirmation.

## Step 5 — Archive
Once publishing succeeds, move the post file from `outputs/posts/post_NN.md` to `outputs/posts/completed/post_NN.md`.

## Next step
Confirm to the user that the post was published and moved to `outputs/posts/completed/`.
