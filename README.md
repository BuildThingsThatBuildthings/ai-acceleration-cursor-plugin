# AI Acceleration for Cursor

AI Acceleration brings the business context saved in your AI Acceleration account into your chats, so drafts start from your business instead of a blank page.

Your Context Cards hold who you are, how you write, how you like to work, and the guardrails you've set. Connect AI Acceleration in Cursor and it can read all your Context Cards, including new ones.

## What you can do

- Build and update your Context Cards right in Cursor. It shows each change first and saves only after you say yes. Edits can be undone; deleting a card is permanent.
- Cursor can build your business profile with you one question at a time, bring in context from the AI you already use, and save the profile once you confirm it in the chat.
- Write listing copy, client follow-ups and updates in your voice, from your cards.
- Cursor can find a prompt in your AI Acceleration prompt library and fill it in from your Context Cards.
- When your saved private listing has confirmed facts, Cursor can write a listing description from those facts and save it to your account as a private draft. You review the exact saved version and can approve it right in the chat.
- If you have a learning roadmap, see its modules and your saved work, and work through a module's next step.
- Cursor can show you what it can use and change it when you ask: limit it to certain cards, turn saving on or off, or turn its access off.

## Who it's for

Real estate professionals with an AI Acceleration account.

## What it won't do

- It doesn't send email or texts, post to social media, change a CRM, or publish anything.
- It doesn't value property, run a CMA, pull MLS data, or read photos or web pages.
- It never changes a card or approves anything until you say yes.
- It works only with your own account.

You're responsible for everything you publish. Check every fact and every Fair Housing question before a draft goes public.

## Set it up

1. Install **AI Acceleration** from the Cursor Marketplace.
2. In Cursor, open **Customize → MCPs**, find **ai-acceleration** and select **Authenticate**.
3. Sign in with your AI Acceleration account, then select **Allow**.
4. Start a chat and try one of these:
   - Set up my AI Acceleration account and business profile here.
   - Use my Context Cards to write a follow-up to a buyer who toured a home yesterday.
   - Find a prompt for my weekly seller update and fill it in from my cards.

Everything else happens in the chat. To see or change what Cursor can use, ask it: "What can you use in my AI Acceleration account?"

## Configuration

There are no API keys to set and no variables to fill in.

- **Server:** `https://mcp.aiacceleration.ai/mcp/context-cards` (streamable HTTP).
- **Sign-in:** OAuth 2.0 with PKCE through your AI Acceleration account. The client ID in `mcp.json` is a public client ID. It has no secret.
- **Scopes:**
  - `context-cards:read` and `learning:read` let Cursor read your cards and roadmap.
  - `onboarding:read` and `onboarding:write` let it read your business profile and save the changes you say yes to.
  - `openid` and `offline_access` keep Cursor signed in without asking again.

## Turn it off

Ask Cursor to turn its access off, or remove the plugin from Cursor at any time.

## What's in this repository

| Path | What it is |
| --- | --- |
| `.cursor-plugin/plugin.json` | Plugin manifest |
| `mcp.json` | The AI Acceleration MCP server and its sign-in settings |
| `skills/get-started/SKILL.md` | Set up the account and build the business profile in the chat |
| `skills/use-my-context/SKILL.md` | Draft from your Context Cards |
| `skills/manage-my-cards/SKILL.md` | Create, edit, undo or delete cards, and change what Cursor can use |
| `skills/find-a-prompt/SKILL.md` | Find a prompt in the library and fill it in from your cards |
| `assets/logo.png` | Plugin logo (512 x 512 PNG) |

The server runs on AI Acceleration's own infrastructure. This repository holds the plugin files only.

## Links

- Tool reference: [aiacceleration.ai/connect-your-ai/tools](https://aiacceleration.ai/connect-your-ai/tools)
- Privacy: [aiacceleration.ai/privacy#ai-connections](https://aiacceleration.ai/privacy#ai-connections)
- Terms: [aiacceleration.ai/terms](https://aiacceleration.ai/terms)
- Support: [aiacceleration.ai/contact](https://aiacceleration.ai/contact) or support@aiacceleration.ai

Published by Build Things That Build Things, LLC (doing business as AI Acceleration).

## License

The files in this repository are released under the [MIT License](LICENSE).
