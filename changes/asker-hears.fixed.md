- **Whoever asks hears.** An agent's turn sent into a session another
  session opened now reports back to the asking session, so its result is no
  longer lost.
- **A workspace still being made says so.** `GET /api/v0/workspaces/{id}`
  names the folder check to wait on, or why it was refused, instead of only
  "no such workspace".
