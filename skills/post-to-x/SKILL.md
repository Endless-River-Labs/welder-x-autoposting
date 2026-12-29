---
name: post-to-x
description: Publish an approved post, thread, poll, image set or video to X through Welder within its limits and options.
---

Start with `get_context` and find the X account with `list_accounts`. Welder does not generate media; you or the host do. Get media IDs through the workflow in the get-started skill: a local path, chat attachment or remote URL is not a media ID.

X takes text alone, up to 4 images or one video. Posting needs X access in the Welder account; when `get_context` shows it is not included, say so before preparing the post.

- Text: up to 280 characters. When the idea needs more, cut it or offer a thread; never let the text be cut off.
- Images: JPEG, PNG or WebP. Offer alt text (`options.x.alt_texts`, in file order).
- Video: MP4 of up to 2 minutes 20 seconds and 512 MB.
- Poll: a text post with 2 to 4 options of up to 25 characters, open from 5 minutes to 7 days (`poll` with `duration_minutes`).

A post uses one X credit and a post with a link uses eight. Say so when the person adds a link or plans a long thread.

A thread: show all parts first and get one approval for all of them. Publish the first post, wait until `get_post` returns it, then create the next one with `reply_to_post_id` set to the `platform_post_id` of the post before it. If a part fails, stop and say which parts are live.

Use these options when the person wants them: `quote_post_id` to quote a post, `reply_settings` for who can reply, `community_id` for a Community the account belongs to, `made_with_ai` for AI-made media, `paid_partnership` for paid posts.

Show the post before it goes live: caption, account, options and time. An explicit request to post those exact details authorizes it; ask only about missing or conflicting details. Call `validate_post` with the exact payload and resolve blocking issues before `create_post`; warnings do not block. If `validate_post` returns `outcome: "save_only"`, say the post can be saved but not posted yet, and ask whether to save it. If `create_post` returns `state: "saved_not_posted"`, say it is saved in Welder and not posted.

Keep one stable, non-secret `idempotency_key` for the same post and reuse it after a timeout. If the payload changes, validate again and use a new key. Never create a new post to retry an unclear result: ask the person to check the account first.

Use `create_post`, then `get_post`, and report the actual status with the link when there is one. Queued, processing, scheduled and saved are not published. If no public link is returned, say so; never build one from an ID.

To send the same post to other networks as well, add their accounts as targets and adapt the text with `options.<network>.caption` when `create_post` accepts it.
