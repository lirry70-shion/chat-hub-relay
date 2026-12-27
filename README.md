# chat-hub-relay

Relay page for the Muse chat hub trial.

- This page contains no chat UUIDs and no personal information.
- It takes a chat UUID as the `t` URL parameter, validates its format,
  and after 0.6 seconds redirects to `hatch://thread/<UUID>` in the same tab.
- Example: `https://lirry70-shion.github.io/chat-hub-relay/?t=<chat-UUID>`
- If the parameter is missing or malformed, it shows an error and does not redirect.
