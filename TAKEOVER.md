# TAKEOVER: SESSION_ACK (ccmsg + session-ack)

Receipts for every message between Claude Code sessions (Marko, 15.11.2026: "we must develop the protocol where everything
is confirmed that it's received"). Rule: MANTRA_MANIFEST modules/session-ack.md.

## The protocol

- Every message has an id `m-<UTC time>-<4 hex>` and a header line the receiver sees:
  `[msg m-… from <sender> · receipts automatic; if no hook: ccmsg ack m-… read]` … text … `[end m-… · reply to <sender>]`.
- States, only forward: `sent` → `delivered` (the route took it: PostToolUse hook on SendMessage / send_message) →
  `read` (the receiving session's UserPromptSubmit hook saw the header) → `done` / `refused` (its Stop hook, with the
  reply's first line; or the session itself: `ccmsg ack <id> refused "why"`). `lost` = the sender's verdict after one
  retry; a late receipt still overrides it. An automatic done never replaces a done/refused the session gave itself.
- Sender: `ccmsg send <to> "text"` prints the wrapped text → pass it to SendMessage → `ccmsg wait <id>` (run in the
  background; long-polls the mailbox, no polling by hand). Timeout (120 s): `ccmsg resend <id>` once, `ccmsg wait` again;
  then `NOT RECEIVED`, said plainly. The sender's own UserPromptSubmit hook also tells it at its next turn when one of
  its open messages changed state.
- Mailbox: `session-ack` on chromium-vm, http://100.102.86.30:8899 (Tailscale address + 127.0.0.1, owner check by
  `tailscale whois`, no token). sqlite in /var/lib/session-ack. Endpoints in the server's docstring.
- No Tailscale (cloud sessions): receipts go as lines in `ACKS/<id>.log` on the hub's main (claude-code, private), via
  git plumbing like session_reply.sh (`CCMSG_GIT_DIR=<hub clone>`). The Mac's `ccmsg wait/status` also read that file.
- Mailbox down: receipts are spooled in ~/.cache/ccmsg/spool.jsonl and sent at the next ccmsg call or hook.

## Two ways, always (5.12.2026)

Marko, 5.12.2026: "the session on my computer is not able to reply back ... fix the system so it can communicate two ways
always." What was found, with the evidence, is in LESSONS.md (5.12.2026). What ccmsg does about it:

- **The block carries a real reply address and the ways back.** Footer: `reply-to name="<exact ListAgents name>"
  session=<session_01…> kind=computer|cloud`, then "how to answer": (1) SendMessage to the session whose name starts with
  the short name (the bracket topic changes), (2) `ccmsg reply <id> "<answer>"`, with the one-line install for a session
  that has no ccmsg, (3) the last paragraph `REPLY TO <id>:`. The header line is unchanged, so old hooks still read it.
- **`ccmsg reply <id> "answer"`**: the whole answer (20 000 characters) goes back with DONE. Tailscale: a mailbox message
  `[re <id>]` to the asker + the receipt. No Tailscale (cloud): one commit on the hub, `ACKS/<id>.log` +
  `ACKS/<id>.reply.md` (`CCMSG_GIT_DIR=<hub clone>`). Neither: exit 4, `REPLY NOT SENT`, said to the user.
- **The Stop hook sends the whole answer**, not only its first line: a receiver with the hooks answers by itself even when
  its Claude never calls SendMessage. `ccmsg wait <id> --state done` and `ccmsg status <id>` print `ANSWER to <id>:`.
- **UserPromptSubmit hook, receiver:** a message with only `from-session="session_01…"` (a cloud session wrote through the
  Remote MCP `send_message`; this CLI has no such tool) gets the order of answering put into the turn's context:
  ListAgents by NAME → SendMessage; else `session_reply.sh`; always `REPLY TO`. **Sender:** receipts and answers that came
  by git are read from the already fetched `origin/main` and told at the next turn; a detached `git fetch` of the hub runs
  at most every 2 minutes, and only while this session has an open message. Nothing runs when no session is running.
- **PostToolUse hook on SendMessage** reads the tool result and says at once what it means: `No agent named` (stale name:
  ListAgents again), a cloud target (one-way: wait for `ccmsg reply`), `offline` (queued until that machine reconnects).
- `ccmsg whoami`: exact name, session id, kind; warns when the session has no Remote Control bridge (then a message to
  another machine carries no reply address at all).

Server-side limits no local change removes: LESSONS.md 5.12.2026.

## Files

- `ccmsg.py`: the CLI and the three hooks (`ccmsg hook prompt|stop|posttool`), stdlib only, never fails a turn
  (errors to ~/.cache/ccmsg/hook-errors.log). Local book of sent messages: ~/.cache/ccmsg/sent.json.
- `server/session_ack_server.py`, `server/install.sh` (`sudo server/install.sh` on the VM), `server/systemd/`.
- `install.sh`: links `ccmsg` (~/.local/bin, or $PREFIX/bin on Termux) and adds the three hooks to ~/.claude/settings.json.

## Where it is installed (15.11.2026)

- chromium-vm: service `session-ack` enabled (core in vmctl services.json, vmsvc.slice, MemoryMax 120M); ccmsg + hooks
  in ~/SESSION_ACK for the VM's own Claude Code.
- Mac: `~/.local/bin/ccmsg` → ~/Developer/SESSION_ACK/ccmsg.py; hooks in ~/.claude/settings.json (UserPromptSubmit,
  Stop, PostToolUse matcher `SendMessage|mcp__.*send_message`).
- Phones (Pixel 7 Termux, Nothing PRoot): not installed; the chain is in the manifest module.

## Proven

- 15.11.2026: Mac → VM mailbox → headless `claude -p` receiver on the Mac with the hooks: read 6 s, done 9 s (note "OK").
  Timeout case: NO RECEIPT → resend → NOT RECEIVED (exit 4), state lost. Git route: ack with the mailbox unreachable
  landed in hub ACKS/<id>.log and `ccmsg wait` saw it.
- That UserPromptSubmit fires for an incoming cross-session message (2.1.323/2.1.325) was read from the transcripts:
  every `<cross-session-message …>` user turn has its UserPromptSubmit hook attachment.

- 5.12.2026: all of "Two ways, always" on a throwaway mailbox (127.0.0.1) and dummy hub repos: send → READ → Stop hook →
  `ANSWER` with both lines; cloud reply by git → `wait` and `status` print it; no hub clone → `REPLY NOT SENT` exit 4;
  timeout → NOT RECEIVED exit 4; the three PostToolUse hints. Live: the installed PostToolUse hook answered a real failed
  SendMessage ("No agent named") with its hint in the same turn.

## Open

- 5.12.2026: not yet watched live: a real cloud session running `ccmsg reply` (needs a hub clone it may push to), and a
  Mac↔Mac round trip with the new Stop hook (only dummy runs; a worker cannot message its own session).

- The first live SendMessage between two interactive sessions with the hooks is still to be watched end to end.
- A cloud session needs the hooks in its repo's `.claude/settings.json` (or a manual `ccmsg ack`), and a hub clone for the git route.
- Refused vs done from the Stop hook is a keyword guess on the reply's first lines; the note always carries the reply.
