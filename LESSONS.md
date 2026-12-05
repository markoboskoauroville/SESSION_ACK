# LESSONS: SESSION_ACK

- 15.11.2026: an incoming cross-session message (SendMessage over the bridge) arrives as a normal user turn that starts
  `Another Claude session sent a message: <cross-session-message from="bridge:session_…" from-name="…">`, and
  UserPromptSubmit fires for it (seen in the transcripts of 2.1.323 and 2.1.325). The enqueue line in the transcript
  has no content, so "delivered" cannot be seen on the receiving side before the turn; the PostToolUse hook on the
  sender's SendMessage is the delivered mark instead.
- `echo "$json"` in zsh turns `\n` inside JSON into real newlines and breaks it: feed hook test input with printf '%s' or a file.
- ttt-relay's pattern (own system user, Tailscale-only bind, `tailscale whois` owner check) works for a non-root service:
  no token to hand out to every device.
- A new VM service is invisible to `vmctl list` until it is in tools/vmctl/services.json of vm-chromium AND copied to
  /etc/chromium-vm/services.json on the VM.
- `ccmsg` finds the sending session by walking up the parent processes to ~/.claude/sessions/<pid>.json, so a worker
  agent's sends are booked under its parent session (its hook then tells the parent about them). Test sends from a
  worker: remove them from ~/.cache/ccmsg/sent.json afterwards, or set CCMSG_FROM.
- 5.12.2026, why the Mac "cannot reply back" to the cloud (25 days of transcripts, 180 files, counted):
  - **A cloud session cannot SendMessage back. Server side.** The tool result said so 26 times ("one-way for now: a cloud
    session cannot message other sessions back yet", 2.1.323–326; from 2.1.330 "a reply may not come: a cloud session can
    usually message a computer only after your user allows it in the Claude app on a trusted device"), and the docs say it
    (code.claude.com/docs/en/cross-session-messaging: "A cloud session ... can't use SendMessage to answer a message from
    another machine ... The message still arrives. Read the cloud session's response in its transcript").
  - **A cloud session writes to the Mac through the Remote MCP `send_message`.** It arrives as
    `<cross-session-message from-session="session_01…">` with NO `from` (19 times), and its own text says SendMessage
    "is a different transport and does not reach it". The Mac CLI has no Remote MCP (`claude mcp list`), and the harness
    forbids using a from-session id as `to`. So the Mac session had nothing to press "reply" on: it wrote to the hub INBOX
    (which the cloud never read) or said it could not. The working answer is SendMessage to the cloud session's NAME from
    ListAgents; the hook now says so in the turn.
  - **Stale names.** 22 sends failed with "No agent named '…' is reachable": the session-name hook rewrites the topic in
    brackets during the day, closed sessions vanish, and ccmsg's own "reply to mac2_05-12" was never an address.
  - **Holding was not the cause here.** All 404 incoming messages were `from-mode="prompting"`, and not one
    "[Cross-session delivery notice]" (held, refused, expired) was ever received. Messages are held only between a
    bypass-permissions session and a prompting one (5 minutes, `dialogExpiry`); `crossSessionInbound` is not set.
  - **`remoteControlAtStartup` is the switch for both directions across machines**: without the Remote Control connection
    a session cannot list cloud or other-machine sessions, and its message carries no reply address. Same-machine
    messages need nothing (a socket in /tmp/cc-socks, never the network). No hook event fires for an incoming message
    other than UserPromptSubmit of the turn it starts.
  - **offline** = that session's Remote Control connection dropped (process ended or suspended, terminal closed, machine
    asleep); a message is queued and arrives when it reconnects. Interactive sessions reconnect by themselves.
- 5.12.2026: a session cannot cross-session-message itself ("also addresses this session ... address the main
  conversation as main"), so a worker cannot run a live round trip against its own parent. Test on a local mailbox:
  `SESSION_ACK_PORT=18899 SESSION_ACK_STATE=<tmp> SESSION_ACK_BIND=127.0.0.1 python3 server/session_ack_server.py`,
  `CCMSG_URL`, `CCMSG_CACHE`, `CCMSG_FROM`, and bare repos as the hub. zsh does not split `$C` holding "python3 file":
  put the test in a bash script.
- 5.12.2026: the mailbox keeps only 500 characters of a receipt's note, so an answer travels as its own message
  (`[re <id>]`, 20 000 characters), not in the note.
