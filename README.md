# Fable

Create an illustrated, narrated story from a short description and open it in your Fable account. Choose a language, ask for character dialogue or make it a musical.

## Connect

The Fable MCP endpoint is `https://engine-api.thefableapp.com/mcp`. The **New stories only** permission allows quotes, creation and progress checks. It cannot search your library or publish a book.

- **Claude custom connector** — Choose the API key option with Bearer authorization. In [Fable Agent Access](https://thefableapp.com/agent-access), create a token with **New stories only**. Enter it in Claude's secure connection field.
- **Claude API** — Use the same URL and set `authorization_token` to the Fable token in your server-side [MCP connector configuration](https://platform.claude.com/docs/en/agents-and-tools/mcp-connector). Keep it separate from your Anthropic API key.
- **Directory connector** — When available, choose Fable and sign in through the connection dialog.

Each Fable token grants access to one account and can spend its balance. Keep it private, never paste it into chat and revoke it in Agent Access when you're done. For shared workspaces, use individual Fable sign-ins.

## Make a story

Try “Make a Fable bedtime story about a tiny whale who is afraid of deep water.” Check the brief and token cost before approving. Creation uses your existing Fable balance. If you leave while the book is being made, ask Claude to check the same job in that conversation. Open the finished link while signed in with the same Fable account.

## Review your experience

Adults who used Fable through an assistant can [review Fable on Trustpilot](https://www.trustpilot.com/review/thefableapp.com). You can ask your assistant to draft or translate your feedback, including what could be better. Choose your own rating and submit it yourself. Leave out private story links and names. Reviews are optional and have no effect on your stories or tokens.

[Help](https://thefableapp.com/faq) · [Privacy](https://thefableapp.com/privacy) · [Terms](https://thefableapp.com/terms-of-service)

© Fable. All rights reserved.
