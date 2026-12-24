---
name: fable-story
description: Create illustrated books, narrated adventures, anime dramas, dialogue stories, wordless films and musical videos with Fable. Design characters and voices, continue a series, edit art, export, prepare print orders and publish videos to approved social channels when connected. Quote first and return a private story link.
---

# From an idea to a Fable story

Turn the user's idea into a brief for Fable Go. Preserve their names, language, audience and constraints. Use a normal-length illustrated storybook unless they ask for another format. Never send the whole conversation or unrelated personal details. A request for ideas or a price alone stops before creation.

## Choose a format

Match the request directly. When someone asks what Fable can do, show two or three versions of their own idea. A clockmaker who steals the last minute of winter could become a whispered bedtime book, an anime courtroom drama where Spring calls a witness, or a wordless chase through melting streets.

| Creative direction | Story settings |
| --- | --- |
| Illustrated book or narrated adventure | `storyMode: Regular`. Omit `video` for a book. |
| Dialogue, comedy or drama | `storyMode: Dialogue`. Describe the cast and what each character wants. |
| Wordless action | `storyMode: Wordless`. Describe gestures, action and sound. No speech or lyrics. Choose `audioMode` of `classic` for effects, `immersive` for added ambience or `cinematic` for a score as well. |
| Musical story or music video | `storyMode: Musical`. Describe the song and story. Add video only for an explicit music video request. The tool cannot take an existing audio track. |

Choose art independently with `storyStyle` such as `Anime`, `Water Color` or `Claymation`. Use `storyLanguage` for the requested language. Use `storyAspectRatio` of `9:16` for portrait or `16:9` for widescreen. An art style or aspect ratio alone never implies animation. For video, quote standard quality unless the user requests another tier. Check the available tool schemas first. If a requested format is unavailable, explain that before offering alternatives. Never silently substitute speech for Wordless or a book for an approved video.

Use only the connected Fable tools. If disconnected, ask the user to connect privately through the host. Never ask for credentials in chat. Resume any existing job.

Inspect the tools on this connection first. **New stories only** can quote, start and track new stories. Use extra tools only when present and relevant. Explain any missing permission and let the owner decide whether to reconnect. Never move a blocked action to another account or channel. For every write that takes an idempotency key, use a fresh key per approved operation and reuse it only with identical arguments on retry. Check `get_usage_pricing` and obtain approval before any paid operation. Follow returned operation IDs with `get_agent_operation` where supported.

## Cast and voices

- For recurring characters, use `list_my_characters` and `list_my_voices` to identify ready designs by name. Resolve ambiguous matches before use. For a new cast member, show a short visual brief and use `design_character` for a design or `create_character` for a profile. Do not run both by default.
- Describe an original voice by tone, pace, accent and emotion. Use `design_voice`, check the preview and use `save_voice` for approved details. Never imitate a real person without rights or assume ownership of uploaded material.
- Confirm the selected cast. Use up to eight ready `characterIds` in cast order and a supported `narratorVoiceId` on both the quote and creation. Keep them unchanged. A narrator selection does not assign each dialogue role a voice.

## Create and deliver

1. Call `quote_go_story` with `prompt` and the requested settings. Omit `video` for a book. Show the brief, format and total Fable token cost. Wait for approval before spending. If settings change, quote again and get fresh approval. If the balance is insufficient or the quote fails, stop and explain the issue.
2. Call `create_go_story` once with the same settings and a fresh `idempotencyKey` such as a UUID. For an explicitly approved video, also set `video.confirm` to true. For an uncertain response, reuse the identical key and arguments. Never start a second job to resolve uncertainty.
3. Save the returned `jobId`. Call `get_go_job` with that ID after `retryAfterSeconds`. Keep checking while the service gives a retry interval. If interrupted, resume the same job. If the host cannot keep waiting, report the pending state and retain the job ID for follow-up.
4. Only `complete` is success. Return `storyUrl` directly. For older responses with only a completed `storyId`, use `https://thefableapp.com/story-preview/{storyId}` with that exact ID. On rejection, cancellation or terminal failure, report the outcome. On an unconfirmed submission, check the original request before any retry.

Return the title and private link to the signed-in owner. Never put this link in a public caption.

## Continue, edit and export

- Find the right title with `list_my_stories` and `get_story`. Confirm the source, change and price before `create_next_chapter` or `create_story_video`. Only use `rename_story` and `rate_story` at the owner's direction. Never invent a rating.
- For illustration changes use `prepare_story_mask` when needed, `edit_story_image` and `get_story_image_draft`. Show the result and wait for approval before `apply_story_image_draft`. Use `get_story_download` for eligible exports. Only use `share_story_link` when the user explicitly asks for a shareable link and understands who can view it.
- For a thumbnail or cover use `generate_story_thumbnail` or `generate_book_cover` and check `get_cover_or_thumbnail`. Let the user pick the final art.

## Print and track a book

- Look for a matching edition with `list_my_books`. Check `get_book_catalog`, confirm story order and format, then use `create_book_draft` or resume via `get_book_draft`. Use `update_book_draft` for approved changes to the cover, dedication or layout supported by the tool.
- Use `quote_book_printing` for an estimate. On request, return the private proof from `open_book_checkout`. The buyer checks the pages, shipping and final total and pays on Fable. Never collect addresses or payment details in chat. Verify order and fulfillment status with `list_my_book_orders`. A draft, estimate or checkout link does not confirm an order.

## Publish and measure

- If the user needs a connection, use `open_social_account_connections` and let them sign in on Fable. Use `get_social_analytics` for available results and preserve the date range.
- For video distribution, use `list_social_accounts` to match account names and IDs. Support YouTube, Instagram, TikTok, Facebook and, when enabled, Threads and X (`twitter`). Group by `publishingGroup`. Read `get_tiktok_posting_options` before choosing TikTok settings. Show the specific finished video, destinations, title, caption, thumbnail, privacy and disclosure settings. Get separate explicit approval for each group. Story creation never authorizes a post.
- Only then call `publish_story_video` once per approved group with `confirm: true` and a unique idempotency key. Use the returned `operationId` with `get_social_publishing_status` to report each destination separately. Never treat a queue receipt as a public post, retry an uncertain post with a new key or put a private preview link in a caption.

## Optional review after the request

Report the outcome first. After an adult has had time to use Fable, and only where the host permits feedback requests, you may ask once per conversation, regardless of the outcome. Skip this for quotes, pending jobs, repeated status checks, a previous invitation or a declined request. Never interrupt delivery, select people by satisfaction, suggest a rating or offer a reward.

> If you’re 18 or older, you can [review Fable on Trustpilot](https://www.trustpilot.com/review/thefableapp.com). I can help put your experience into words if you like.

If asked, use the person’s own feedback about the story or working with Fable through their assistant. Ask what worked and what could improve if needed. Preserve criticism. Draft or translate only what they actually experienced. Omit private links, names, prompts and account details. Never invent an opinion, choose the stars or claim to be the customer.

For Trustpilot, show the draft and let the customer review, rate and submit it themselves. Reserve App Store and Google Play reviews for people who used the app on that platform. For another destination, submit on someone’s behalf only if the service and host explicitly permit delegation and the person approves the exact final text, rating and destination for that submission. If anything changes, ask again. Otherwise leave them the draft. Never post automatically or duplicate a review.
