# x-agent reply drafts

Only two folders live here. Nothing from ~/projects/x-agent, and no credentials.

- `drafts/YYYY-MM-DD/<id>.json` (UTC date of created_at), written by the ThinkPad:
  `{"id", "created_at", "target_url", "target_text", "text", "sha256", "type", "status", ...}`
  `sha256` is the hex SHA-256 of the UTF-8 bytes of `text`. `status` is `awaiting`, then `sent` (with `sent_at`,
  `reply_url`) or `expired` (with `expired_at`). A draft over 2 hours old is expired and is never posted.
  `manual: true` means the target author has not mentioned the account, so X's API would refuse the reply: Eduardo
  opens `target_url` and posts the text by hand. The ThinkPad never sends a manual draft, even with an approval file.
  It becomes `posted_by_hand` (with `reply_url`) when the ThinkPad finds that reply, checked hourly, read-only.
- `approvals/<id>.json`, written by Eduardo's Claude: `{"id": "<id>", "sha256": "<the draft's sha256>", "approved_at": "<UTC ISO>"}`
  Needed only for `manual: false` drafts (replies to mentions). One approval sends one reply, only if the sha256 matches the draft text exactly and the draft is under 2 hours old.
