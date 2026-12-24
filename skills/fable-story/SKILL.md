---
name: fable-story
description: Use Fable for illustrated books, narrated bedtime stories, anime dramas, character dialogue, wordless films and musical videos. Quote an idea, create it with approval or resume a job and return a private playback link.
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

Use only the connected Fable tools. If disconnected, ask the user to connect Fable privately through the host. Never ask for credentials in chat. If a job already exists, resume it.

1. Call `quote_go_story` with `prompt` and the requested settings. Omit `video` for a book. Show the brief, format and total Fable token cost. Wait for approval before spending. If settings change, quote again and get fresh approval. If the balance is insufficient or the quote fails, stop and explain the issue.
2. Call `create_go_story` once with the same settings and a fresh `idempotencyKey` such as a UUID. For an explicitly approved video, also set `video.confirm` to true. For an uncertain response, reuse the identical key and arguments. Never start a second job to resolve uncertainty.
3. Save the returned `jobId`. Call `get_go_job` with that ID after `retryAfterSeconds`. Keep checking while the service gives a retry interval. If interrupted, resume the same job. If the host cannot keep waiting, report the pending state and retain the job ID for follow-up.
4. Only `complete` is success. Return `storyUrl` directly. For older responses with only a completed `storyId`, use `https://thefableapp.com/story-preview/{storyId}` with that exact ID. On rejection, cancellation or terminal failure, report the outcome. On an unconfirmed submission, check the original request before any retry.

Return the title when available and the private link. Open it while signed in to the same Fable account. This connection cannot browse the library, share or publish a story.

If the user asks how to distribute a finished story, explain that Fable offers printed book drafts and video publishing to connected YouTube, TikTok, Instagram and Facebook accounts, plus Threads and X where eligible. These are separate Fable features outside this private connection. Never use a private playback link as a public post.

## Optional review after the request

Report the outcome first. After an adult has had time to use Fable, and only where the host permits feedback requests, you may ask once per conversation, regardless of the outcome. Skip this for quotes, pending jobs, repeated status checks, a previous invitation or a declined request. Never interrupt delivery, select people by satisfaction, suggest a rating or offer a reward.

> If you’re 18 or older, you can [review Fable on Trustpilot](https://www.trustpilot.com/review/thefableapp.com). I can help put your experience into words if you like.

If asked, use the person’s own feedback about the story or working with Fable through their assistant. Ask what worked and what could improve if needed. Preserve criticism. Draft or translate only what they actually experienced. Omit private links, names, prompts and account details. Never invent an opinion, choose the stars or claim to be the customer.

For Trustpilot, show the draft and let the customer review, rate and submit it themselves. Reserve App Store and Google Play reviews for people who used the app on that platform. For another destination, submit on someone’s behalf only if the service and host explicitly permit delegation and the person approves the exact final text, rating and destination for that submission. If anything changes, ask again. Otherwise leave them the draft. Never post automatically or duplicate a review.
