# What we can learn from Claude Code, Codex, and Manus

## The runtime, in three sentences

An agent runtime is **one loop**: give the model context, let it call tools, append the results, repeat until it stops asking. Everything else — UI, subagents, memory, permissions — is engineering *around* that loop: keep the context small and cache-friendly, keep the loop steerable mid-flight, keep the UI decoupled so nothing blocks it. Claude Code, Codex, and Manus are all exactly this, and they differ only in the engineering around the loop.

## Why learn from coding agents at all

A travel agent and a coding agent runtime are the same problem:

- Many tools the model has to reason across (search, book, edit / grep, run, edit)
- A real UI layer — a terminal is a minimal one, but it renders diffs, plans, pickers, permission dialogs, progress
- The same two pains: context blowup and latency — theirs are *worse* than ours (repos are bigger than hotel listings)
- The same requirement: steerable mid-task, natural to talk to, doesn't have to be restarted when you change your mind

And they are the strongest proof points available: used daily by millions, demonstrably smooth, and — because Codex is open source and Claude Code's source became public — we can see not just what they built but **what they changed over time**. We get their lessons without paying for their mistakes.

---

## 1. They are all single-agent

We run multi-agent coordination (orchestrator → executor). All three of them run **one agent**:

- Claude Code: literally `while (true)` in `src/query.ts`. Loop exits when the response contains no tool calls.
- Codex: the same loop in `core/src/session/turn.rs`.
- Manus: their own writeups describe one loop iterating ~50 tool calls per task inside a sandbox. (Caveat for accuracy: in 2025 they added "Wide Research" — subagent fan-out for parallelizable workloads. Single loop at the core, subagents as a scaling tool.)

The routing and planning our orchestrator does in code, they moved **into the model** and spent the engineering budget on the loop instead. Manus is the important proof point here: they optimize for messy real-world tasks — book a flight, research, transact — with dirtier tool results than any coding agent, and the single loop is what carries their long-horizon work. If it scales for them, it scales for a travel agent.

## 2. Context: fewer tokens is the whole game

Every one of them treats tool output as the #1 cost and does the same two things:

**Trim at the source.** Codex truncates every tool output middle-out (keep head + tail, `…N tokens truncated…`), applied twice. Claude Code caps shell output at 30k chars, file reads at 2,000 lines.

**Offload the rest, keep a pointer.** Claude Code writes any result > 50k chars to disk; the model gets a 2KB preview + the path, and can read it back if needed. Manus goes furthest: **the filesystem is the context** — web pages and documents go to files, only the path stays in the window, and they credit exactly this for being able to run long-horizon tasks at all. Claude Code even deletes retroactively: old tool results get overwritten in history with `[Old tool result content cleared]`, keeping the last 5.

Ours is the same problem with different nouns: a hotel search returns ten pages. Filter and re-rank **inside the tool**, give the model ~12 offers as compact JSON with stable `offer_id`s, cache the full payload where the UI and later turns can fetch it. Works in our current architecture today.

## 3. State fills in while the loop runs

The loop and the world are decoupled: state can be updated *while the model is mid-turn* — by the UI, by a background worker — and the agent picks it up at the top of the next iteration as an injected **diff** ("since your last step: user selected DL427; price watch found a cheaper room"). Codex calls this the world-state diff; Claude Code does it as system-reminder attachments.

This is an unlock for us: a background worker can prefetch availability, warm caches, refresh prices — filling state in parallel — and the agent absorbs it next iteration without being interrupted. Same mechanism handles the user clicking a card mid-turn.

## 4. Two kinds of parallelism

**While the model is working:** tool calls run in parallel when safe. Claude Code marks every tool `isConcurrencySafe`; consecutive safe tools (reads, searches) run as one batch, cap 10; mutating tools run alone. Codex executes tool calls as concurrent futures while the model stream is still arriving. For us: flight search + hotel search + weather in one batch instead of three round-trips.

**Subagents.** In all three systems a subagent is not a different kind of thing — it is the same loop instantiated again, and that uniformity is the design. Claude Code spawns them by recursively calling its own `query()` function; foreground ones stream every step back to the parent, background ones return an id immediately and report back via notifications, and the parent can send messages *into* a running one (queued, delivered at its next iteration — the same steering mechanism the human uses). Codex is even cleaner: a subagent is a full sibling session with its own input/output queues, created by the same constructor as the root; the parent talks to it with `send_message` / `wait_agent` / `interrupt_agent`, its permission requests bubble up to whichever UI is watching (as a badge when unfocused), and trees of agents survive restart. The lesson: don't build a second architecture for subagents — make one loop cheap to instantiate, give it an address, and let it be paralleled.

## 5. The UI: shared state, four channels

Neither agent ever touches its frontend. Traffic splits into four channels, and rigidity comes from conflating them:

| Channel | What | Blocks? |
|---|---|---|
| Display events | deltas, progress, **cards** | never |
| Blocking asks | permissions, confirmations | only the asking tool; session stays live |
| Steering input | anything said/clicked mid-run | queued, drained next iteration |
| Shared state | mode, todos, selections | UI subscribes; agent reads diffs |

**Claude Code** (one JS process): a 34-line Zustand-shaped store — `getState` / `setState` / `subscribe`. Tools write it, React components subscribe to slices, everything re-renders on change. The transcript deliberately stays out of it (separate stream); blocking asks are promises resolved by whichever responder answers first (button, typed text, policy hook).

**Codex** (cross-process — the shape that fits us): every agent is a queue pair — ops in, events out — with a protocol server owning the agent and every frontend as just another client. State reaches clients as replicated events.

**For us:** server-authoritative trip state in our own tables → ops in / events out over WebSocket → frontend Zustand store materializes it → agent reads per-turn diffs. Then "book the Hilton" typed in chat and clicking the Hilton card are the *same mutation* through two doors: the model calls `select_hotel(offer_id)`, the click sends the op — one state, both surfaces update, agent knows either way. Rule that makes it hold: **no state changes via prose** — if the model didn't call the tool, nothing happened.

Honest cost: shared selections force the "which one is latest" question (multiple searches, multiple trips). It's solvable and worth solving — explicit focus pointer + one named slot per selection (a trip has one `selected_hotel` per stay; searches are history, slots are current truth) — but it's real work, not free.

---

## If we take three things

1. **Trim + offload tool results** (compact JSON + ids to the model, full payload cached) — this sprint, no architecture change, biggest token/latency win.
2. **Cards as display events + one steering queue** — kills the interrupt rigidity without touching the orchestrator.
3. **Spike the single loop against our current design** — the industry evidence says it wins; a two-way spike is how we find out on our workload.
