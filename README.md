# Fable

Give Claude a character and a twist. Fable can turn them into an illustrated bedtime book, a narrated adventure, an anime drama with character dialogue, a wordless short or a musical video. Get a free token quote, approve the version you want and open the private link in Fable.

## Connect

The Fable MCP endpoint is `https://engine-api.thefableapp.com/mcp`. The **New stories only** permission allows quotes, creation and progress checks. It cannot search your library or publish a book.

- **Claude custom connector** — Choose the API key option with Bearer authorization. In [Fable Agent Access](https://thefableapp.com/agent-access), create a token with **New stories only**. Enter it in Claude's secure connection field.
- **Claude API** — Use the same URL and set `authorization_token` to the Fable token in your server-side [MCP connector configuration](https://platform.claude.com/docs/en/agents-and-tools/mcp-connector). Keep it separate from your Anthropic API key.
- **Directory connector** — When available, choose Fable and sign in through the connection dialog.

Each Fable token grants access to one account and can spend its balance. Keep it private, never paste it into chat and revoke it in Agent Access when you're done. For shared workspaces, use individual Fable sign-ins.

## Try the same idea three ways

> Quote an illustrated bedtime book about a lighthouse that walks inland to find a lost sailor. Use gentle narration. No video.

> Turn that idea into an anime drama. Let the sailor and the lighthouse argue over which of them is lost. Quote only.

> Price a wordless film where a moving beam of light leads the sailor home. Use widescreen, rain and footsteps. Wait for approval.

Video requires an eligible account. Ask explicitly for animation and check its cost first. For a musical video, describe the song and story. The tools do not take uploaded songs.

## From a private story to a release

This plugin keeps stories private. With a separate personal MCP connection, Fable also supports [print drafts and social publishing](https://thefableapp.com/docs/for-agents/README.md). Choose connected YouTube, TikTok, Instagram and Facebook accounts, plus Threads and X where enabled. Approve each post separately.

## Make a story

Try “Make a Fable bedtime story about a tiny whale who is afraid of deep water.” Check the brief and token cost before approving. Creation uses your existing Fable balance. If you leave while the book is being made, ask Claude to check the same job in that conversation. Open the finished link while signed in with the same Fable account.

[Help](https://thefableapp.com/faq) · [Privacy](https://thefableapp.com/privacy) · [Terms](https://thefableapp.com/terms-of-service)

© Fable. All rights reserved.
