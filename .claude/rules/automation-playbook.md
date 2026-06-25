# Automation Playbook — driving the VM effectively

How to use the `qemu-vm-control` MCP well. This MCP doesn't "control a VM" — it
drives a **deeply nested, lossy, mostly one-way channel**. Internalise the layer
model and the rest follows.

## The layer model (know where you are)

```
host ──ssh──► QEMU / RED OS  (layer 1)   ◄── ssh_execute reaches ONLY here
                  └─ Citrix (Wfica window)
                       └─ inner Windows/Linux ─ tmux ─ nvim/app   ◄── ONLY xdotool + screenshots
```

Two hard truths everything follows from:

1. **The boundary is real.** `ssh_execute`, files, `cat`, the clipboard — all
   stop at layer 1. Inside Citrix you have exactly two verbs: **inject input**
   (xdotool: type/click/keys) and **read pixels** (screenshot + OCR).
2. **The channel is flaky and blind.** Input can be dropped or mis-timed; you
   cannot read back text except by screenshotting it. Treat every inner-layer
   action as *unconfirmed until verified*.

Check which layer you're on before acting: `get_active_window_info` — a `Wfica`
WM_CLASS means you're pointed at the Citrix client (inner session), not a host
window.

## Tool selection (decision tree)

- **On layer 1 (RED OS host)?** → `ssh_execute` for anything scriptable. It's
  20–40× faster and actually reliable. Package installs, file ops, reading
  config, checking processes.
- **Inside Citrix?** → UI automation only. Then, to act on a specific element:
  1. **Name its visible text** → `click_text` / `find_text` (exact pixels, no
     guessing). First choice for buttons, menus, labels.
  2. **Dense / ambiguous screen** → `mark_screen` then `click_mark(n)`.
  3. **Tiny / low-contrast target** → `zoom` then `click_zoomed`.
  4. **Last resort** → raw `click(x, y)` from a screenshot. Expect to verify.
- **Entering text inside Citrix?** → `type_text` (now Shift-safe) or, when it
  matters, `type_and_verify`.

## The core loop: verify, don't trust

Never trust an exit code or "no error" inside Citrix. Bracket every burst:

```
screenshot → act → verify (OCR) → only then proceed
```

- After a click that should change state: `verify_text("<expected new text>")`.
- After an action with a slow redraw (palette, page load, command): don't guess
  a `wait()` — use `wait_for_text("<expected>")`.
- After typing into a field that matters: `type_and_verify(text, expect=...)`.
- When you can't name expected text, `take_screenshot` and read it yourself.

A zero pixel-diff after a keyboard burst usually means **focus was stolen**, not
that nothing was needed — see Recovery.

## Typing inside Citrix

- Shifted characters (`#`, `:`, `!`, uppercase) are reliable now — Shift is held
  as a sustained modifier per run (README Known Issue #7). Don't reintroduce
  `xdotool type` for ASCII.
- Typing is **slower** than it looks (held-Shift + Citrix latency). Budget for
  it; prefer short bursts.
- The clipboard does **not** cross the Citrix boundary (Known Issue #3) — do not
  rely on `paste`/`set_clipboard` to inject text inside; type it.
- Newlines are sent as real `Return` presses, safe in editors (Known Issue #2).

## Recovery moves

- **Focus stolen mid-task** (later keys do nothing): re-assert focus by clicking
  the target window/field, confirm with `get_active_window_info` /
  `verify_text`, then redo the burst. Keep bursts short so a steal corrupts less.
- **Wrong window raised by a click** (Known Issue #5): there's no reliable
  Alt+Tab; use the in-app taskbar / window controls and verify every switch.
- **Typed the wrong thing into an editor:** in nvim, `Escape` then repeated `u`
  (undo) until "Already at oldest change" returns to the saved state (works when
  the buffer started unmodified). Always probe in a **scratch buffer**, never the
  user's file.
- **`type_and_verify` failed:** if you have a safe field-clear combo, pass it as
  `clear_first` and let it retry; otherwise clear deliberately and retry once.

## Make each session compound

The quirks are environment-specific and stable. Persist what you learn:

- `project_save_advice(title, content)` for task-specific lessons.
- For cross-session facts about *this* environment, see the agent memory note
  `citrix-shift-key-race` and add others as you find them.

## Batching vs verifying (tension)

`run_actions([...])` cuts round-trip latency by sending a sequence in one call —
great for high-latency Citrix. But you can't see or verify mid-batch. Rule of
thumb: batch the *setup* (focus, open menu, wait), then verify; don't batch an
irreversible step you haven't confirmed the precondition for.
