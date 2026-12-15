# x-agent reply drafts

Only two folders live here. Nothing from ~/projects/x-agent, and no credentials.

- `drafts/YYYY-MM-DD/<id>.json` (UTC date of created_at), written by the ThinkPad:
  `{"id", "created_at", "target_url", "target_text", "text", "sha256", "type", "status", ...}`
  `sha256` is the hex SHA-256 of the UTF-8 bytes of `text`. `status` is `awaiting`, then `sent` (with `sent_at`,
  `reply_url`) or `expired` (with `expired_at`). A draft over 2 hours old is expired and is never posted.
- `approvals/<id>.json`, written by Eduardo's Claude: `{"id": "<id>", "sha256": "<the draft's sha256>", "approved_at": "<UTC ISO>"}`
  One approval sends one reply, only if the sha256 matches the draft text exactly and the draft is under 2 hours old.
