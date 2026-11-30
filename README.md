# GOOSE_MAX_TURNS: native proof (AIDA-2879)

Evidence for the PR "eugenedeng: Cap each Goose turn at 200 tool-call rounds".

Recorded on a macOS Blox workstation with `buzz-macos-validation`. The setup:
- A packaged debug build of the PR commit, plus one proof-only commit that lowers the cap from `"200"` to `"3"` so the cap is quick to hit.
- A local relay, a disposable identity, and the bundled Goose (`goose-acp`) running Anthropic `claude-sonnet-5-5`.

## What it shows

- The running goose-acp process had `GOOSE_MAX_TURNS=3` in its env.
- The agent was asked to run 8 shell commands, one tool call per response. It ran 3 (the file holds `1,2,3`).
- The turn then ended. Goose recorded `resourceExhausted`, and the Stop button went away.
- The agent posted a reply in the thread: "⚠️ I couldn't finish that: I've reached the maximum number of actions I can do without user input. Would you like me to continue?" The app also shows a "Couldn't finish" pill.

The cap counts assistant rounds, not single tool calls. When the agent was allowed to batch, it made all 8 calls in parallel within 2 rounds and finished normally.

![thread](cap-reply-thread.png)

![recording](goose-max-turns.gif)
