# The assistant

**✦ AI** in the toolbar (`Ctrl+I`) opens a side panel where an AI model changes the open scene for you: "add a red
sphere that bounces", "light this like a sunset", "write a script that makes the player jump with Space". It works
through the same tools as the [MCP server](Command-Line-and-MCP#mcp-server-for-coding-agents): it looks the scene up before changing it,
every value it sets is checked against the engine's own field lists, and scripts that don't compile are rejected.

- **Sign in** to the provider you use, on your own account: **Anthropic** (Claude), **OpenAI** or **Google Gemini**
  with an API key from their consoles, **OpenRouter** with its own sign-in page (no key to copy), or a **local or
  compatible server** (Ollama, LM Studio, vLLM, a gateway) by its URL. A key is checked by listing the account's
  models before it's kept, then stays in this browser (in `localStorage` with "Stay signed in", otherwise only for the
  session) and is only sent to that provider. Scripts of projects you play run in the same page, so only play
  projects you trust while signed in. Subscriptions such as Claude Pro or ChatGPT Plus can't be used: the providers
  don't let other apps sign in with them.
- **Changes show at once and are undoable**: each tool call is one step in the editor's undo history (`Ctrl+Z`), and
  **↶ Undo** under a reply takes back everything it did. Deleting objects or scripts asks first (an option in the
  account screen). Nothing is changed during Play.
- **Pictures:** with a model that sees images, the assistant can take a screenshot of the scene to check its work,
  and 📷 sends one with your next message.
- Replies stream in; the model's reasoning shows under **Thinking** where the provider sends it, and the tokens each
  reply used are under it. The model and (for Claude) the effort are picked under the message box or in the account
  screen (click the provider name in the panel's header). **New chat** starts over.
