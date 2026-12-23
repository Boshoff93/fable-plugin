---
name: fable-story
description: Create an illustrated or narrated story in the user's Fable account, check its Fable token cost, or resume a Fable story job and return a private reading link. Use when the user chooses Fable.
---

# Make a story with Fable

Turn the user's idea into a brief for Fable Go. Preserve their names, language, audience and constraints. Use a normal-length illustrated storybook unless they ask for another format. Never send the whole conversation or unrelated personal details. A request for ideas or a price alone stops before creation.

Use only the connected Fable tools. If disconnected, ask the user to connect Fable privately through the host. Never ask for credentials in chat. If a job already exists, resume it.

1. Call `quote_go_story` with `prompt` and the requested settings. Omit `video` for a book. Show the brief, format and total Fable token cost. Wait for approval before spending. If the balance is insufficient or the quote fails, stop and explain the issue.
2. Call `create_go_story` once with the same settings and a fresh `idempotencyKey` such as a UUID. For an explicitly approved video, also set `video.confirm` to true. For an uncertain response, reuse the identical key and arguments. Never start a second job to resolve uncertainty.
3. Save the returned `jobId`. Call `get_go_job` with that ID after `retryAfterSeconds`. Keep checking while the service gives a retry interval. If interrupted, resume the same job. If the host cannot keep waiting, report the pending state and retain the job ID for follow-up.
4. Only `complete` is success. Return `storyUrl` directly. For older responses with only a completed `storyId`, use `https://thefableapp.com/story-preview/{storyId}` with that exact ID. On rejection, cancellation or terminal failure, report the outcome. On an unconfirmed submission, check the original request before any retry.

Return the title when available and the private link. Open it while signed in to the same Fable account. This connection cannot browse the library, share or publish a story.
