# Notes: Telegram, Google Docs & Calendar on OpenClaw

- **Telegram:** created the bot with BotFather and added it in OpenClaw (`openclaw configure` > Channels > Telegram, DM policy "pairing"). Validated with `openclaw status --deep` (Telegram ON/OK) and by messaging the bot. The first token appeared in a screenshot, so I revoked it with `/revoke` and used the new one.
- **Zapier:** free account with an MCP Server exposing Google Docs (create document) and Google Calendar (create event), connected with a dedicated test Google account, not a personal one.
- **Zapier MCP in OpenClaw:** added with `mcporter config add zapier --url https://mcp.zapier.com/api/v1/connect --client-name openclaw` and authorized via OAuth.
- **Issue 1 (OAuth callback):** the callback pointed to `127.0.0.1:36277` on the VPS. Fixed by forwarding that port from VS Code (Remote-SSH) and authorizing in my local browser.
- **Issue 2 (agent did not see Zapier):** from Telegram the agent said it had no Zapier. `mcporter` had only been run via `npx`, and the server was not registered globally. Fixed with `npm i -g mcporter` and `mcporter config add ... --scope home` (`~/.mcporter/mcporter.json`).
- **End-to-end test:** vague message ("I need a document for tomorrow") -> the agent asked for details -> I gave title, content and meeting time -> Google Doc created, calendar event created (1 Dec 2026, 10:00-10:30 Chile, doc link in the description) and completion confirmed in Telegram.
- **Issue 3 (tool call):** the first `execute_zapier_write_action` call failed (parameters not passed correctly); the agent retried with `params` as a JSON object and it worked.
- **Content and date:** the agent invented placeholder achievements for the doc and said so. It also computed "tomorrow" in UTC, so I gave the explicit date and timezone.
- **Privacy:** only test accounts used; names and emails masked; no keys or tokens in the screenshots or files.
