# Vivaldi workspace helper 

I would like to implement a scheme in which I have keyboard shortcuts that will jump immediately to a specified workspace in Vivaldi, and create a new window with the workspace if that workspace is not already open in an existing window. So if I create a shortcut ^⌘c for the Claude workspace, the following would happen when i press ^⌘c:
    - Vivaldi activates
    - if there's a window bound to the workspace "Claude", that window activates
    - otherwise, a new window is opened and assigned to that workspace.  

Tools that could be used include Keyboard Maestro, AppleScript, Vivaldi/chrome extension, whatever else you recommend.

## Rejected approach: pure Keyboard Maestro + built-in shortcut (2026-08-04)

First attempt: just send Vivaldi's built-in `Control-N` "Go to Workspace N"
shortcut (already bound `^1`-`^9` in Settings → Keyboard) after ensuring a
window exists. **Rejected as destructive**: if the current frontmost window
isn't already on the target workspace, and no *other* window has that
workspace either, the shortcut reassigns the *current* frontmost window to
the target workspace — silently hiding whatever tabs were showing (they
don't close, but become invisible except via `^⇧A` tab search or
most-recent-tab navigation). A naive macro can't tell those two cases apart
without knowing which workspace every open window currently has — Vivaldi
exposes no such thing via window titles, the macOS Window menu, or the
accessibility tree (confirmed empirically: an `entire contents` walk of a
window's UI element tree bottoms out through the page's own web content,
never branching into the toolbar/workspace-switcher at all).

## Decided approach (validated 2026-08-04)

Vivaldi's internal React/Redux workspace store *does* expose exactly the
needed state — `Map<workspaceId, windowId>` for every open window, keyed by
workspace (so a given workspace can only be active in one window at a time)
— but it's not a public API. It's reached via the Chrome DevTools Protocol
(CDP), using the same technique validated in the sibling project
`vivaldi-theme-switcher`: harvest `__webpack_require__` by pushing a no-op
chunk onto `window.webpackChunkgapp_browser_react`, then scan the module
factory registry for a unique source-code signature
(`getActiveWorkspaceId(e){return this.getState().activeWorkspaces.get`) to
find and instantiate the workspace store module. Module IDs aren't stable
across Vivaldi builds; the signature string is, since it's unminified
Vivaldi source text embedded in the bundle.

This lives in Vivaldi's `main.html` (a single shared invisible host document
for the whole browser — not per-window `window.html`, which is just the
visible chrome). Confirmed store methods:
`getWorkspaces()` (all workspaces), `getActiveWorkspaces()` (live
`Map<workspaceId, windowId>`), `getWorkspaceById(id)` (→ name). No
setter/assignment method exists — the store is read-only, confirmed via
`Object.getOwnPropertyNames(Object.getPrototypeOf(store))`. So assignment
still goes through a native Vivaldi UI action, but only ever against a
**brand-new blank window** (safe — nothing to lose), never the possibly-
unrelated frontmost one.

Assignment mechanism, final version: **not** the `Control-N` keystroke
(first attempt — unreliable, raced against the new window's focus timing
even with generous delays and an explicit re-focus). Instead, System Events
clicks the native menu path **Window → Other Workspaces and Tabs →
`<name>` → Activate** (confirmed reliable). This is a true native NSMenu
(unlike Vivaldi's web-rendered browser chrome), addressable by workspace
*name* directly — no need to derive/track a slot-position digit at all.
Menu traversal in System Events: a menu bar item's dropdown, and a menu
item's own submenu, are both reached via `menu 1 of <element>` (singular);
`menus of <element>` (plural) silently returns nothing. Also: querying/
clicking another app's menu structure via System Events requires that app
to be frontmost first — a backgrounded app's menu bar reports its top-level
items but not their contents.

This collapses the original 4 cases to 2 branches, queried live via CDP
before acting:
- **Workspace found in the map** → `chrome.windows.update(windowId, {focused: true})` directly (works even across macOS Spaces — confirmed).
- **Workspace not found** → `chrome.windows.create()` (blank window) → click the workspace's `Activate` menu item to assign it.

### Components (this repo)

- **`bridge/workspace-jump.js`** — Node script, `node workspace-jump.js
  "<WorkspaceName>"`. Connects to Vivaldi's `main.html` CDP target, runs the
  harvest, and either focuses the right window directly or creates a blank
  one and assigns it via the Window-menu click, all in one call — nothing
  further needed from the caller. Requires `npm install` in `bridge/` first
  (dependency: `chrome-remote-interface`).
- **`wrapper-app/VivaldiDebugLauncher.applescript`** — source for the
  compiled `/Applications/Vivaldi Debug.app`. Always launches/activates
  Vivaldi with `--remote-debugging-port=9222` (Chromium can't add the flag
  to an already-running process, so this must be the *only* way Vivaldi
  ever gets cold-started). Also handles `on open location` so it can forward
  URLs if ever pointed at by something else — registered with LaunchServices
  as an http/https handler, though it turned out **not** eligible to appear
  in System Settings' "Default web browser" picker (likely because it's a
  compiled AppleScript applet — Apple probably excludes that category from
  the picker specifically as an anti-hijacking measure; a real fix would
  mean rebuilding it as a compiled native app, not worth it for what's a
  narrow edge case — see below).
- Keyboard Maestro (external, not in this repo) — one macro per workspace.

### Accepted tradeoffs

- **Security**: `--remote-debugging-port` has no built-in auth; any local
  process running as the same user could read/control Vivaldi (sessions,
  cookies, everything) via it. It's loopback-only (not network-reachable),
  and ordinary webpages are blocked from reaching it too (Chromium validates
  the WebSocket `Host` header against DNS-rebinding). Risk is specifically
  "something with local code execution as you decides to look" — accepted
  as reasonable for a personal single-user machine.
- **Default browser**: `Vivaldi Debug.app` is *not* the system default
  browser (couldn't get it listed as a candidate). This only matters for a
  narrow edge case — a stray link click from another app cold-starting
  Vivaldi without the flag before any workspace hotkey has run that
  session, breaking the *next* hotkey press until Vivaldi is quit and
  relaunched via the wrapper. Regular `Vivaldi.app` remains the default
  browser for normal link-opening; the debug flag is only needed at the
  moment a workspace hotkey actually fires, and the Keyboard Maestro macros
  already launch via the wrapper themselves regardless of system
  default-browser status. Mitigate the residual edge case, if desired, by
  adding `Vivaldi Debug.app` to Login Items so it's always the first thing
  running each session.

### Keyboard Maestro macro (one per workspace)

`workspace-jump.js` handles everything itself, including assigning the
workspace (via the Window-menu click through `osascript`/System Events)
when it creates a new window — KM doesn't need to send any keystroke or
click anything itself. It always prints one distinct stdout token as its
last line, so KM can still branch on outcome for alerting on failure (its
Execute Shell Script action only captures stdout by default, not stderr —
the more detailed diagnostic text is still on stderr for manual/Terminal
use):

| Output starts with | Meaning | KM should |
|---|---|---|
| `FOCUSED` | Existing window focused | Nothing more |
| `ASSIGNED` | Blank window created and assigned | Nothing more |
| `NOT_DEBUG_MODE` | Can't reach CDP port — likely a non-debug Vivaldi is already running (see "Accepted tradeoffs" above) | Alert: quit Vivaldi, relaunch via "Vivaldi Debug" |
| `ERROR:<message>` | Some other failure | Alert with the message |

**Note**: the menu-click needs macOS **Accessibility** permission for the
calling process (distinct from the **Automation** permission used for
reading state) — Keyboard Maestro Engine needs this for its own native
keystroke/UI-scripting features anyway, so it's very likely already
granted; if not, System Settings → Privacy & Security → Accessibility will
prompt/need it added the first time.

1. Trigger: Hot Key (e.g. `^⌘C` for "Claude")
2. Action: "Execute Shell Script", **save result to a variable** (not "to
   Nothing" — needed for step 3 to test it). Use `node`'s absolute path —
   KM's Execute Shell Script doesn't load `.zshrc`/`.zprofile`, so a
   Homebrew-installed `node` won't be on its PATH otherwise (confirm your
   own path with `which node` — this was `/opt/homebrew/bin/node` when
   validated):
   ```
   open -a "/Applications/Vivaldi Debug.app"
   /opt/homebrew/bin/node ~/Developer/vivaldi-tools/vivaldi-workspace-helper/bridge/workspace-jump.js "Claude"
   ```
3. "If/Then" on that variable's text: starts with `NOT_DEBUG_MODE` or
   `ERROR:` → "Display Text Briefly" / notification with the variable's
   contents, so a failure is visible instead of the hotkey silently doing
   nothing. (No action needed for `FOCUSED`/`ASSIGNED`.)

Build one macro by hand, then duplicate per workspace, changing only the
trigger key and the workspace name in step 2 — no digit/slot-position
tracking anywhere, in KM or the script, since assignment now targets the
workspace by name via the Window menu.

## Second feature: toast + jump for auto-routed background tabs (2026-08-08)

Vivaldi's "open websites in workspaces automatically" rule (Settings →
workspace rules) can route an incoming URL — opened from another app, or
clicked while browsing — into a window/workspace that isn't currently
focused, with nothing telling the user it happened. This adds a visible
toast naming the destination, with click-to-jump and a keyboard-shortcut
fallback.

**Key decision: this does *not* extend `bridge/workspace-jump.js`'s CDP
model.** The sibling `vivaldi-theme-switcher` project already solves "react
immediately to Vivaldi workspace/tab events" a different way: it patches
Vivaldi's own `main.html` to load a plain JS file (`custom.js`) that runs
*inside* Vivaldi's process and calls `workspaceStore.addListener(...)`
directly — no external process, no CDP connection to keep alive. Given the
stated intent to eventually merge this feature's functionality with the
theme-switcher, this feature follows that same injected-script pattern
instead.

That still leaves one gap the theme-switcher's pattern doesn't need to
solve: getting an *external* hotkey press into the already-running injected
script, for the "jump to last routed tab" fallback. The options considered:

- **CDP one-shot** (matching `workspace-jump.js`'s existing style) — works,
  but reintroduces the `--remote-debugging-port` dependency this feature
  otherwise wouldn't need at all.
- **Native messaging** (`chrome.runtime.connectNative`) — would let Chromium
  itself manage the external process, but whether that API even works from
  this privileged non-extension `main.html` context is unconfirmed, and
  didn't seem worth the risk to validate over the simpler option below.
- **A tiny local WebSocket relay** (chosen) — the injected script opens an
  *outbound* `WebSocket` to a small local Node process (`relay/server.js`,
  just the `ws` package); an external hotkey hits that process over plain
  HTTP (`curl`), which relays the request over the existing WebSocket and
  returns the reply. No CDP, no debug port, no bespoke client needed for the
  hotkey side at all — just `curl`.

This also opened a bigger question: could the *same* relay approach replace
CDP for the original per-workspace jump feature too, removing the
`--remote-debugging-port` requirement (and `wrapper-app/`) entirely, making
the whole tool shareable as a plain GitHub repo? Yes, in principle — but
that means rewriting already-relied-upon Keyboard Maestro macros and
retiring the debug launcher, which is a materially bigger and riskier change
than adding a new feature. **Explicit decision: scope the relay to this new
feature only.** `bridge/workspace-jump.js`, `wrapper-app/`, and the existing
per-workspace macros are untouched. If the relay proves reliable in daily
use, migrating the original feature onto it — and retiring CDP/the debug
port/wrapper app entirely, opening the door to open-sourcing the tool — is a
natural follow-up, not started here.

### Design

`injected/workspace-route-watcher.js` (loaded via `injected/install.sh`,
same technique as `install-vivaldi-mods.sh`):

- Resolves the workspace store the same way as `custom.js` (same signature
  string). Tracks the last real focused window id via
  `chrome.windows.onFocusChanged` (ignoring `WINDOW_ID_NONE`, which fires
  when Vivaldi itself loses focus to another app, so a rule firing while the
  user is elsewhere still compares against the right window).
- On `chrome.tabs.onCreated`, if the tab's window isn't the last-focused one,
  waits for `chrome.tabs.onUpdated` (`status: complete`) or a 2s timeout to
  get a real title, resolves the destination workspace name by
  reverse-looking-up `getActiveWorkspaces()`, and shows a
  `chrome.notifications` toast. `chrome.notifications.onClicked` jumps
  straight to the tab.
- Also opens a `WebSocket` to `relay/server.js` and handles
  `{type:"jumpLastRouted"}` requests from it the same way notification
  clicks are handled — this is the *only* thing the relay can trigger, a
  much narrower surface than CDP's general remote-eval.

`relay/server.js` — WebSocket server (page connects in) + a single HTTP
route, `GET /jump-last-routed` (hotkey calls in via `curl`), correlated by a
per-request id with a 3s timeout. Kept alive via
`relay/com.aaron.vivaldi-workspace-relay.plist` (LaunchAgent).

### Verified 2026-08-08

Confirmed end-to-end against the live app (Vivaldi 8.1.4087.62), without
using an actual configured workspace rule — instead simulated the trigger
condition directly (`chrome.windows.create({focused:false})` +
`chrome.tabs.create` in that window), which exercises the same
`chrome.tabs.onCreated`-in-a-non-focused-window path a real rule match
would:

- Webpack harvest + workspace store resolution succeeded on first try
  (returned all 7 real workspace names).
- Detection fired, `chrome.notifications.create` succeeded (visible in
  `chrome.notifications.getAll()`; not visually screenshotted).
- The injected script connected to the relay automatically after a Vivaldi
  restart; `curl http://127.0.0.1:8877/jump-last-routed` round-tripped
  correctly both when nothing had been routed yet (`NO_RECENT_ROUTE`) and
  after a synthetic route (correctly focused the exact window and selected
  the exact tab, confirmed via a follow-up CDP query).
- Confirmed the relay recovers: reports `NOT_CONNECTED` immediately when the
  page disconnects.

**Not yet verified** (needs the user's own follow-up): a *real* configured
workspace rule with an actual link click/external-app open; whether the
macOS notification banner is visually granted/visible (API calls succeeded
without error, but this wasn't screenshotted); the relay running as an
actual loaded LaunchAgent rather than a plain background process (loading
it was blocked by an automated permission check during this session, since
installing a persistent auto-starting service is the kind of action worth a
human's explicit go-ahead rather than doing it silently).

### Real-world testing found two bugs and prompted a UI redesign (2026-08-08, later same day)

Testing against a real, already-configured workspace rule (github.com →
"Devel") surfaced two bugs the synthetic test above didn't:

1. **cmd+click was only sometimes detected.** Root cause found by installing
   a temporary debug listener via CDP and watching real events: cmd+click
   doesn't create the tab directly in the destination window. It creates it
   as a background tab in the *current* window first (matching normal
   cmd+click semantics), and Vivaldi's rule engine then *moves* it to the
   destination window a moment later. `chrome.tabs.onCreated` only ever saw
   the first step (same-window, correctly not flagged), and the actual
   cross-window move fires `chrome.tabs.onAttached`, which nothing was
   listening for. Confirmed the fix by scripting the exact same two-step
   sequence via CDP (`chrome.tabs.create` in the focused window, then
   `chrome.tabs.move` to another window) and watching `onAttached` catch it.
   Opening a URL from another app (confirmed via Spotlight) or the address
   bar apparently *does* create the tab directly in the destination window in
   one step, so `onCreated` alone already covered that path — both listeners
   are needed, not just one.
2. **A brand-new window's own initial tab was misdetected as a background
   route** (e.g. cmd+N showed a spurious toast for its own about:blank tab;
   cmd+T, a same-window new tab, correctly did not). Cause: `onCreated` for
   that first tab can fire before the corresponding `onFocusChanged` event
   for the new window itself catches up, so the tracked "last focused
   window" was still stale at the instant of the comparison. Fixed by also
   listening to `chrome.windows.onCreated` and trusting its `focused` flag
   immediately, rather than waiting on `onFocusChanged`.

Separately, once the feature was working, the user asked to drop
`chrome.notifications` entirely in favor of a custom in-page toast: shown in
the upper-right of the *current* (i.e. currently-focused) window's viewport,
configurable display duration, exact wording `"<domain> tab opened in 🤓
<workspace>\nClick or ⌥⌘J to switch"`, and an in-page keyboard shortcut so
jumping doesn't require Keyboard Maestro at all while the toast is visible.

This forced a second injection point. `workspace-route-watcher.js` runs in
`main.html`, which is invisible and has no viewport — it cannot draw
anything on screen itself. The toast is drawn by a new sibling script,
`injected/window-toast.js`, injected into `window.html` (Vivaldi's visible
*per-window* chrome document; confirmed via CDP that `chrome.windows`/
`chrome.runtime` are reachable there too, same as `main.html`). `main.html`
broadcasts a `vwh-show-toast` runtime message (`chrome.runtime.sendMessage`,
no target ID — delivered to every extension page); every open window's
`window-toast.js` instance receives it, but only the one whose own window id
matches the message's `displayWindowId` actually renders anything. Clicking
the toast, or pressing ⌥⌘J while it's showing (listener only attached while
visible, not global), sends a `vwh-jump-request` message back to
`main.html`, which does the actual focus/activate — reusing the same
`jumpToTab(windowId, tabId)` helper the relay path already used.
`injected/install.sh` was generalized to patch both `main.html` and
`window.html` (each script only checks for/inserts its own tag, so this
still coexists with `vivaldi-theme-switcher`'s tag in `main.html`).

Verified end-to-end again after this rewrite (simulating the real
create-in-current-window-then-move-to-destination sequence via CDP): the
toast rendered with the exact requested text in the focused window's
`window.html` only (confirmed the *other* window's instance rendered
nothing), and both the click path and the ⌥⌘J path correctly focused the
destination window, activated the correct tab, and dismissed the toast. One
inconclusive data point: in one synthetic-click test the tab-activation half
of the jump worked but the window-focus half didn't visibly stick — the
*identical* code path (`jumpToTab`) fully succeeded moments later via the
keyboard-shortcut test, so this looks like an artifact of triggering a
"click" via CDP script while the real OS focus was on Terminal (not
something to expect in normal use, where Vivaldi already has focus when the
user actually clicks or presses the shortcut) rather than a real bug — worth
a quick sanity check with a genuine mouse click, but not blocking.

**Still not yet verified**: the actual visual appearance/styling of the
toast (never screenshotted, only checked via DOM inspection over CDP); the
`⌥⌘J` shortcut against a genuine hardware key-press (only synthetic
`KeyboardEvent` dispatch was tested) and whether it collides with any
existing Vivaldi shortcut binding.

### More real-world bugs found and fixed (2026-08-08, still later same day)

Live use against real workspace rules surfaced a deeper issue than either
prior round, plus three smaller ones. All fixed and re-verified via CDP
(again against the live app, not a sandbox).

**A tab's own workspace is not the same thing as its window's displayed
workspace, and the difference is exactly where this feature was wrong.**
`workspaceStore.getActiveWorkspaces()` (what every workspace-name lookup so
far had used) only reports which workspace each *window* is currently
*displaying* — but per the planning doc's very first "Rejected approach"
section, a window can hold tabs from other workspaces too, hidden until that
workspace becomes the displayed one. When a rule routes a tab to a workspace
that has no window of its own, Vivaldi doesn't necessarily create one — it
can park the tab, hidden, inside whatever window it lands in, which keeps
displaying its own, different, already-open workspace. Confirmed this isn't
even a rare edge case: a live check found over a dozen tabs from tonight's
own earlier testing already in exactly this state (tagged as the "Devel"
workspace internally, physically sitting in a window displaying "Tech",
because "Devel" never had its own open window all evening). The fix,
confirmed by inspecting a live `chrome.tabs.Tab` object over CDP: every tab
carries its own workspace id directly, in a JSON string on
`tab.vivExtData.workspaceId` — completely independent of
`getActiveWorkspaces()`. `resolveWorkspaceForTab(tab)` now reads that
instead, fixing both the toast's reported name and, transitively, the jump
target.

Reading the correct workspace name was only half of it — **jumping to a tab
whose workspace isn't currently displayed doesn't bring it on screen either.**
Confirmed live: calling `chrome.tabs.update(tabId, {active:true})` on such a
tab does mark it internally active, but the window's displayed workspace
(per `getActiveWorkspaces()`) doesn't change, so nothing new becomes visible
— exactly matching the original "no setter/assignment method exists" finding
for the workspace store itself. The fix reuses the *existing* mechanism:
`jumpToTab` now checks whether the destination window is already displaying
the tab's workspace, and if not, asks `relay/server.js` (a real OS process,
unlike page JS) to run the identical Window-menu-click AppleScript
`bridge/workspace-jump.js`'s `activateWorkspaceViaMenu` already uses. This
required extending the relay's WebSocket protocol to be bidirectional: it
already relayed hotkey-triggered requests *into* the page; now the page can
also send a request *out* (`{type:"activateWorkspace", requestId,
workspaceName}`), correlated by the same requestId pattern, just with the
roles reversed. Confirmed live: activating "Devel" this way not only
switched the display but pulled the routed tab along into whichever window
the activation actually landed in — Vivaldi keeps a workspace's tabs
together on activation, so the end result (the user can actually see and
reach the tab) holds even though the specific window differed from the one
`chrome.windows.update` had targeted moments earlier (see the small
unresolved item on that below).

Three smaller bugs, all fixed in the same pass:

- **Cmd+N regression.** The previous fix (trusting `chrome.windows.onCreated`'s
  `focused` flag) still wasn't reliable enough on its own — event ordering
  between a new window's `onCreated` and its first tab's `onCreated` isn't
  something to depend on. Replaced the whole cached-focus-tracking approach
  (`lastKnownFocusedWindowId` plus its `onFocusChanged`/`onCreated`
  listeners) with a simpler, more robust check: on any candidate tab, wait
  `BACKGROUND_CHECK_DELAY_MS` (200ms) and then query
  `chrome.windows.getLastFocused()` fresh, live, at decision time, rather
  than trusting anything cached from earlier events. Confirmed live: a real
  `chrome.windows.create({})` (focused, like Cmd+N) no longer produces a
  toast for its own initial tab.
- **⌥⌘J silently never fired.** Root cause: the handler checked `e.key ===
  "j"`, but holding Option on macOS remaps `e.key` to whatever
  dead-key/special character that modifier produces on the current layout
  (e.g. "∆" for Option+J on a US layout) — never the literal letter. Fixed
  by checking `e.code === "KeyJ"` instead, which identifies the physical key
  independent of modifiers/layout. Worth flagging for future-self: the
  *first* "verified working" claim for this shortcut, earlier the same day,
  wasn't actually valid — that test fed a synthetic `KeyboardEvent` with
  `key: 'j'` directly, which is exactly the value a real Option-held
  keypress never produces, so it could never have caught this bug. Retested
  properly this time with `key: '∆', code: 'KeyJ'` (what a real press
  actually produces), confirming the fix.
- **Missing blank line in the toast text.** `\n` with `white-space:
  pre-line` renders as a single line break, not a blank line between the two
  requested lines. Changed to `\n\n`.

**Unresolved, minor**: in one test, `chrome.windows.update(windowId,
{focused:true})` didn't durably change `chrome.windows.getLastFocused()`'s
answer when driven from a CDP script while real OS focus was on Terminal —
consistent with the same flakiness noted in the very first round of testing
today, and still believed to be specific to driving focus changes from a
script rather than a real user session (where Vivaldi already has focus when
the user actually acts), not a bug in normal use. As noted above, Vivaldi's
own tab-follows-workspace-activation behavior papers over this anyway for
the hidden-workspace jump case. Not reproduced or investigated further
given it hasn't affected any real (non-scripted) interaction tonight.

### Jumping to a windowless workspace was silently reassigning an existing window (2026-08-08, still later)

The previous round's fix for "jump to a tab whose workspace has no window"
worked (it correctly brought the tab on screen), but *how* it did so was
wrong: it activated the workspace via whatever window the AppleScript menu
click happened to land on, force-switching that window away from whatever
*it* was already displaying. That's exactly the silent-reassignment problem
described in this doc's very first "Rejected approach" section — the entire
reason this project doesn't just use Vivaldi's built-in per-workspace
shortcut. Reintroducing it, even only for this one code path, broke the
project's own founding principle.

Fixed by making `jumpToTab` mirror `bridge/workspace-jump.js`'s own
two-branch decision exactly instead of inventing a different one:

- Workspace already has a window → focus *that* window (moving the routed
  tab into it first, if it's parked somewhere else — the "consolidate into
  the correct existing window" case).
- Workspace has no window → create a **new blank window**
  (`chrome.windows.create({})`), ask the relay to run the same
  `activateWorkspaceViaMenu` assignment `workspace-jump.js` uses (no extra
  focus call needed first — a freshly created window is already the focused
  one, same as `workspace-jump.js`'s own comment about this), then move the
  routed tab into it.

This needed `jumpToTab`'s signature to change from `(windowId, tabId,
workspaceName)` to `(tabId, workspaceId, workspaceName)` — the tab's
*current* window at detection time is no longer a meaningful input at all,
since the target window is now always resolved fresh from the workspace,
never from wherever the tab happened to land. `workspaceId` (already
captured from `vivExtData` at detection time) is what's used to look up an
existing display window via `getActiveWorkspaces()`, since matching by id
rather than name-string is more precise anyway.

One related bug caught while wiring this up before it ever shipped: the
toast's display-only fallback text, `"(unknown workspace)"`, was being
echoed straight back through the jump-request message as if it were a real
workspace name — `jumpToTab` would have tried to create/activate a
workspace literally named `"(unknown workspace)"` for any tab whose
workspace couldn't be resolved. Fixed by keeping the raw (possibly `null`)
`workspaceName`/`workspaceId` in the message data used for the actual jump,
and applying the `"(unknown workspace)"` fallback only in `window-toast.js`'s
displayed text, never in the data forwarded onward.

Verified live: moved a real, pre-existing tab (tagged via `vivExtData` for
the "Work" workspace, which had no window open all session) into another
window to trigger detection, then called the fixed `jumpToLastRoutedTab()`.
Confirmed a brand-new window was created (window count went from 3 to 4, not
just reshuffled), "Work" became displayed there, the tab moved in and became
active, and — critically — the two other already-open windows' displayed
workspaces were completely unchanged before and after.

### The real windowless-workspace case still didn't detect at all, plus a wrong icon (2026-08-08, still later)

Real usage (Claude Code links, workspace "Claude") surfaced that the
previous fix's test wasn't actually representative of the true "no window
at all" case, plus a separate, simpler icon bug.

**Root cause, found by installing a temporary debug listener and watching
every event live over CDP**: when a rule targets a workspace with *no window
open anywhere*, Vivaldi doesn't move the tab cross-window at all — it just
tags the tab in place, in whatever window it was created in (typically the
focused one, since that's where a new background tab from cmd+click always
starts), via a `vivExtData` update roughly 300ms after creation. Confirmed
directly: `tab.windowId` never changed through the tab's entire observed
lifecycle, and `onAttached` never fired once. This means the *previous*
"windowless workspace" fix and its "Work" test weren't actually testing this
scenario — that test used `chrome.tabs.move` to relocate the tab to a
different existing window, which does fire `onAttached` and isn't what
Vivaldi does when there's truly no window to move to. Since our only two
detection paths (`onCreated`, gated on "is this a different window than
focused", and `onAttached`, gated on "did this tab just arrive via a
cross-window move") both require the tab to either start in, or move to, a
window other than the focused one, and this case does neither, detection
had a real, total blind spot for exactly the scenario the toast/jump feature
most needs to cover — a routed tab silently invisible, hidden in a window
displaying something else, with no signal at all that it happened.

Fixed with a third, independent detection path:
`chrome.tabs.onUpdated`, gated on `changeInfo.vivExtData` being present
(fires precisely when Vivaldi tags a tab's workspace, confirmed live it's a
distinguishable field, not something to infer from a broader "any update"
check). On that signal, `checkWorkspaceTagThenHandle` checks directly
whether the tab's own workspace (via `resolveWorkspaceForTab`) differs from
whatever its *current* window is displaying — regardless of whether the tab
ever changed windows at all — and routes into the same `handleBackgroundTab`
used by the other two paths. This is a fundamentally different check than
the other two (workspace-tag mismatch vs. background-window membership),
covering a case they structurally cannot.

Separately, **the toast's emoji was wrong for every workspace except one**:
`window-toast.js` had a single hardcoded `WORKSPACE_EMOJI` constant ("🤓"),
copied from the user's own example text in the original request — which
turned out to unknowingly be "Tech"'s actual configured emoji from Vivaldi's
own workspace settings (each workspace has a real, user-configurable `emoji`
field, confirmed via `getWorkspaces()`). So every toast, regardless of
destination, showed Tech's icon. Fixed by resolving the emoji the same way
as the name — from the tab's own workspace via `vivExtData` — and passing it
through `routedTab.workspaceEmoji` end to end, with a generic `❓` fallback
only for the rare unresolved case, replacing the static constant entirely.

Verified live, all three fixes together in one pass: created a claude.ai tab
directly in the focused window (the exact real-world repro, Claude workspace
had no window), confirmed `lastRoutedTab` populated correctly
(`workspaceEmoji: "🤖"`, Claude's real emoji), confirmed the toast text
showed 🤖 instead of 🤓, and confirmed `jumpToLastRoutedTab()` created a
genuine new window for Claude without disturbing the two other already-open
windows.

### Removed the settle delay, and confirmed the new-window path via a real click (2026-08-08, still later)

A further "new window not created" report turned out, on inspection of live
window/tab state, to most likely be a timing/sequencing artifact from
testing (an earlier test's leftover Claude window had already been closed
and replaced by a fresh one from the user's own real clicks, which is
actually the fix working correctly) rather than a fresh bug — but this was
also the first time the *real* click path got tested end-to-end (previous
verifications called `jumpToLastRoutedTab()` directly, skipping
`window.html`'s actual `chrome.runtime.sendMessage`). Confirmed live with an
actual DOM `.click()` on the toast element: detection, message delivery, and
new-window creation all worked identically to the direct-call tests. Added
`console.error` logging on jump failure in the `vwh-jump-request` handler
regardless, since nothing currently round-trips a failure back to the toast
(it already dismissed itself) — a silent failure there would otherwise leave
no trace at all.

Separately, acted on a good catch: `waitForTabInfo`'s up-to-2-second wait
for `status: "complete"` existed only to get a real page *title* for the
toast — which no longer displays a title at all (the redesigned toast text
is `"<domain> tab opened in <emoji> <workspace>"`). Removed the wait
entirely at first, but a live re-test caught a real regression before
shipping it: `url` (needed for the domain) isn't always populated
immediately either — one test showed a genuinely empty `url` at the instant
of detection. Landed on a middle ground, `waitForUrl`: resolve immediately
if the tab already has a URL (the common case, confirmed most of the time),
otherwise fall back to a much shorter bounded wait (1000ms, down from
2000ms) for `chrome.tabs.onUpdated` to report one. Re-verified: detection
now completes in under a second end-to-end with a correctly-populated
domain, instead of only after however long the page took to finish loading.

### The toast's own top edge was hidden behind Vivaldi's toolbar chrome (2026-08-08, still later)

A further "new window still not created" report, plus a very concrete
companion clue -- "clicking works only if you click the second line" --
pointed at something more specific than a logic bug: a portion of the toast
itself wasn't actually clickable. Inspected `window.html`'s live DOM
structure over CDP and found the cause directly: the toast was positioned
`top: 16px` relative to the *whole window*, but the actual web content
viewport (`.webpageview`/`webview`) started well below that (`y: 54` in the
inspected window, with a visible tab strip) -- meaning the toast's top
portion (roughly its first line) was rendered *underneath* whatever
toolbar/tab-strip chrome occupies that gap. `document.elementFromPoint()`
hit-testing at the toast's top edge confirmed it directly: something else
was receiving the click there, not the toast div. Since most users
naturally click near the top/center of a two-line toast, this silently
swallowed the majority of click attempts -- fully explaining both the
"only the second line works" report and, very plausibly, the *previous*
"new window not created" report too (a click that never registered looks
identical to a jump that silently failed).

Fixed by positioning the toast relative to the content viewport's own
`getBoundingClientRect()` instead of the window's -- `getContentViewportRect()`
finds the first `.webpageview`/`webview` element with non-zero size and
anchors `top`/`right` to its edges (falling back to the window's own edges
if no viewport element is found), which is also a more literal match for
what was originally asked for: "upper right of the web content viewport for
the current window," not the window as a whole. Verified live: hit-tested
four points spanning the toast's full height (top edge, first-line area,
middle, bottom edge) and confirmed all four now resolve to the toast div
itself, then confirmed clicking specifically at the former dead zone (the
top edge) correctly creates a new window end-to-end.

### Distinguishing how a tab was opened, and a fourth detection path for in-place foreground reassignment (2026-08-08, still later)

A natural follow-up question -- can a tab's origin (click, cmd+click,
address-bar entry, external app) be determined -- turned into real design
input once tested live, using the same debug-hook technique as always
(installed temporary listeners, asked for one real action at a time,
compared results):

| Action                     | `onCreated` fires? | `tab.active` | `openerTabId` |
|----------------------------|---------------------|--------------|---------------|
| cmd+click                  | yes                 | `false`      | set           |
| Address bar + Enter        | **no** (navigates in place) | --    | --            |
| External open (`open <url>`) | yes               | **`true`**   | absent        |

`tab.active` at creation time turned out to be exactly the signal needed --
already present on every tab object, no new instrumentation required. It
captures the real intent directly: cmd+click deliberately backgrounds the
tab, while an external open (and by the same logic, anything else meant to
be seen immediately) is `active: true`. Address-bar entry turned out to be a
non-issue for this feature entirely -- it never creates a new tab at all, so
it can never hit any of this code, and (matching what was found much
earlier) Vivaldi doesn't apply workspace rules to in-place navigation
either.

This fed into two real behavior refinements from live testing an actual
external link:

1. **External link routed to a workspace with an existing window
   elsewhere**: the tab goes there, but Vivaldi does *not* raise that window
   automatically -- so the existing passive click-to-jump toast needs to
   keep firing here (it already does; `tab.active` doesn't change anything
   about this path).
2. **External link routed to a workspace with *no* window at all**:
   confirmed live, Vivaldi does *not* create a new window for this case --
   it reassigns the *current foreground window's own displayed workspace*
   in place and loads the tab there. This is exactly the silent-reassignment
   behavior the whole project has always tried to avoid, just happening
   natively, entirely outside this tool's control, and invisible to every
   detection path built so far -- by the time any of them would check, the
   tab's workspace and its window's displayed workspace already agree, so
   nothing looks mismatched at all.

Added a fourth, independent detection path for case 2:
`workspaceStore.addListener` (the exact subscription mechanism
`vivaldi-theme-switcher` already uses for its own workspace-change
reactions, but never previously used in this project, which had only ever
called the store's one-shot getters). On each store change, compares the
*currently-focused* window's displayed workspace against a continuously
maintained baseline (`lastKnownFocusedWorkspaceId`), and -- critically --
only fires if there's a matching entry in `recentActiveTabWindows` (a
tab created with `active: true` in that same window within the last
`FOREGROUND_TAB_CORRELATION_MS`). That correlation is the whole point: without
it, this would also fire for the user's own manual workspace switches via
Vivaldi's own UI, which aren't routed tabs at all and shouldn't get a
route-related toast. This case gets its own distinct wording end to end --
`window-toast.js` now handles a `variant: "foreground-switch"` message with
"Foreground window switched to `<emoji>` `<name>`," no click/keyboard
target at all (the window is already on screen; there's nothing to jump
to).

First live test surfaced a genuine race between this new path and the third
(`onUpdated`/`vivExtData`) one: that path fires the instant a tab gets
tagged with its workspace, which can land *before* Vivaldi finishes the
in-place reassignment -- so at that instant the workspace still looks
windowless, and the old click-to-jump toast fired incorrectly (with correct
text, just the wrong toast entirely, moments before the real switch landed).
Fixed by having `checkWorkspaceTagThenHandle` skip firing whenever the tab
is already sitting in the currently-focused window -- that specific
situation is now understood to mean "either this resolves via the fourth
path, or nothing will ever change it," neither of which the click-to-jump
toast is the right response to. Re-verified live after the fix: the exact
same repro (an `active:true` tab routed to a windowless workspace, in the
focused window) now correctly produces only the new "Foreground window
switched" toast, with no spurious click-to-jump toast beforehand.

### Raising existing background windows, wording/opacity polish, and a global ⌥⌘J (2026-08-08, still later)

Four more refinements from continued live use, the first three
straightforward, the fourth (raising an existing background window)
surfacing a genuinely important discovery.

**Wording, dismiss-on-click, and opacity.** The "foreground-switch" toast
text changed to "Vivaldi changed window to `<emoji>` `<name>`", and both it
and (the not-yet-existing) informational toasts needed click-to-dismiss
rather than doing nothing on click. Generalized `window-toast.js`'s
`showToast` around a `variant` field: `"route"` (default) stays fully
interactive (click/⌥⌘J → jump); anything else is informational (click →
dismiss only). Also added `TOAST_OPACITY` (a background-alpha constant,
`0.6` by default) so the toast is translucent rather than solid, per
request -- text stays fully opaque either way, only the background fades.

**Raising an existing background window.** The user's own further testing
found one more gap: an externally-opened URL routed to a workspace that
*does* already have a window (just not the focused one) doesn't get raised
either -- Vivaldi just leaves the tab sitting there unfocused, exactly like
a cmd+click route would. Added a fifth behavior (not a new detection path --
it layers onto the existing three): if the tab landing in that other window
was originally foreground-intent, `handleBackgroundTab` raises the window
itself (`chrome.windows.update(..., {focused:true})`) and shows "Raised
window with `<emoji>` `<name>`" instead of the click-to-jump toast.

Implementing this exposed a real bug, caught by testing with **genuine**
external-open data rather than trusting a synthetic reproduction --
something this project has repeatedly needed to do, and here again the
synthetic version turned out to be misleading. The first version checked
`tab.active` on the *settled* tab (after `waitForUrl`), matching the
already-established `freshTab` pattern used everywhere else in
`handleBackgroundTab`. It never triggered. Installing a debug hook and
watching a real `open https://github.com/anthropics` from Terminal (routed
to a workspace with an existing, unfocused window) showed exactly why:
Vivaldi's own routing resets `tab.active` to `false` the moment the tab
lands via a cross-window move, *regardless of whether it started as
`active: true` or `active: false`*. A synthetic `chrome.tabs.move()` test
showed the identical reset, confirming it's a genuine, general Chromium/
Vivaldi tab-move behavior, not an artifact of either test. This means
`active` read on the tab at any point *after* a cross-window move is
useless for this purpose -- both cmd+click and external-open converge to
the same `false` value once landed, so they become indistinguishable
exactly when it matters. The fix: capture `tab.active` in
`chrome.tabs.onCreated` itself, before anything can move or mutate it, into
`tabOriginalActiveState` (a bounded `tabId -> boolean` map), and have
`handleBackgroundTab` look *that* up instead of trusting the settled tab's
current value. Re-verified live with the corrected logic: the same
create-then-move repro now correctly shows "Raised window with `<emoji>`
`<name>`" in the right window.

**Global ⌥⌘J.** Real-world use surfaced that the shortcut being scoped to
"only while a toast is visible" was a real problem in practice:
`TOAST_DURATION_MS` (8s) is easy to miss if attention is elsewhere for a
moment, and once the toast auto-dismissed, its keydown listener was removed
right along with it -- so the shortcut would appear to "just not work" for
completely mundane timing reasons, confirmed live via a debug hook logging
every keydown reaching `window.html` (nothing matching ⌥⌘J was ever
captured; the toast had already dismissed by the time it was pressed).
Changed to a single global listener attached once at `init()`, decoupled
from any toast's lifecycle entirely -- pressing it always asks `main.html`
to jump to whatever was most recently routed (a new `vwh-jump-last-routed`
message, handled by the existing `jumpToLastRoutedTab()`), the same
"whatever's most recent" semantics the relay's `jumpLastRouted` already
has, just reachable directly in-page. A toast's own click-to-jump
(`jumpToActiveTarget`) still targets that specific toast's tab and is
unchanged. Re-verified live: routed a tab, waited past `TOAST_DURATION_MS`
so the toast fully auto-dismissed, then dispatched ⌥⌘J with none visible --
correctly jumped anyway.

**Aside, unrelated to this feature's own code but worth recording:** this
session's restart-warning notifications (`PushNotification`, used before
every Vivaldi restart during testing) turned out to rarely fire as an
actual out-of-band alert -- it consistently reported "not sent, terminal is
active," meaning the chat text was the only real signal most of the night.
Aaron already has a working, always-fires local notification mechanism for
this machine: global `~/.claude/settings.json` hooks (`Stop` -> `"[DONE] —
<dir> — <time>"`, `Notification` -> `"[REQ] <message> — <time>"`) that both
call `osascript -e 'display notification ...'` directly, independent of
Claude Code's own terminal-activity suppression. Adopted the same direct
`osascript` call (tag `"[CAUTION]"`, matching the bracket-tag convention)
for future mid-task pre-action warnings in this project instead of relying
on the `PushNotification` tool.

### ⌥⌘J's real ceiling, and a skip-condition regression that silently dropped notifications (2026-08-08, still later)

**⌥⌘J cannot work while the page has keyboard focus, confirmed live and
architectural, not fixable in JS.** Real repro (cmd+click, click into the
actual page content, press ⌥⌘J for real) against a debug hook logging
*every* keydown reaching `window.html` -- not just ⌥⌘J -- captured zero
events, twice. `<webview>` content runs in a separate process from
`window.html`; keydowns occurring there don't bubble to our
`document.addEventListener`. Vivaldi's own shortcuts (Cmd+T, Cmd+W, etc.)
work everywhere because Vivaldi intercepts them at a native, privileged
level no amount of injected page JS can reach. Since the page having focus
is the normal state right after clicking a link -- exactly when ⌥⌘J would
be reached for -- this is a real ceiling on the in-page shortcut, not a bug
to chase further. The relay's curl endpoint, bound to a real OS-level
hotkey via Keyboard Maestro, has no such limitation (global hotkeys aren't
gated on DOM focus at all) and remains the reliable path for a shortcut
that always works. Left ⌥⌘J as best-effort (works when focus happens to be
on Vivaldi's own chrome) rather than removing it.

**Separately, a real regression, found and fixed:** the skip-condition
added earlier (see "Distinguishing how a tab was opened, and a fourth
detection path for in-place foreground reassignment" above) to fix the
click-to-jump-vs-foreground-switch race was too broad. It skipped
`checkWorkspaceTagThenHandle`
firing for *any* tab sitting in the focused window with a workspace
mismatch, on the assumption that `onWorkspaceStoreChanged` would always
pick it up instead. But that path's correlation (`recentActiveTabWindows`)
only ever tracks `active: true` tabs. A background (`active: false`)
cmd+click tab routed to a windowless workspace *also* never leaves the
focused window (identical to the foreground case, just via a different
mechanism -- Vivaldi tags it in place either way), so it hit the same skip
and then had no path left to notify through at all -- a silent, total drop.
Confirmed live via the user's own real repro: after closing a window this
feature had created for a workspace, a subsequent cmd+click back to that
now-windowless workspace produced no notification whatsoever. Fixed by
tightening the skip condition to require the *exact* match
`onWorkspaceStoreChanged` itself checks for
(`recentActiveTabWindows.get(tab.windowId) === tab.id`), not just "sitting
in the focused window." Re-verified live: the precise repro (an
`active:false` tab created directly in the focused window, never moved,
targeting a windowless workspace) now correctly fires the click-to-jump
toast again.

### A wrong-window raise bug, a native fallback that already existed, and reconsidering the Keyboard-Maestro-free approach (2026-08-09)

**Bug: raised the wrong window under the right label.** Real-world testing
found a new combination the fifth case (see above) hadn't been exercised
against: a *workspace-less* frontmost window, plus a target workspace with
no window of its own. Repro: with a window that has no workspace binding at
all in front, and no window bound to "Devel," externally launch a URL a rule
maps to Devel. Observed: the toast read "Raised window with Devel," but the
window actually raised was displaying "Work." Contrast: the identical action
with a Devel-bound window already open correctly raises *that* window, with
an accurate label.

Root cause, worked out from the existing code without needing a fresh debug
hook (though the fix below still needs live re-verification, not yet done):
the fourth case's in-place reassignment of the frontmost window (see
"Distinguishing how a tab was opened..." above) apparently only applies when
the frontmost window is *already* workspace-bound. With no workspace binding
on the frontmost window at all, Vivaldi instead drops the new `active:true`
tab into some other, unrelated, already-open window (Work) -- tagging the
tab with the target workspace (Devel) via `vivExtData` without ever making
that window actually display it. `handleBackgroundTab`'s raise branch used
`routedTab.windowId` (the window the tab happens to be sitting in) to raise,
but `routedTab.workspaceName` (the tab's *own* workspace) to label -- and
had implicitly assumed these always describe the same window. They don't
here. Same underlying category of bug this project keeps running into (a
tab's own workspace vs. the workspace its containing window displays), just
newly surfaced in the raise branch specifically.

Fix: only take the raise branch once `findWindowDisplayingWorkspace` (already
used elsewhere in this file for exactly this purpose) confirms
`routedTab.windowId` really is displaying `routedTab.workspaceId`. Otherwise
fall through to the ordinary click-to-jump toast -- which turns out to be
exactly the right behavior already, not a new special case: it correctly
announces "opened in Devel, click to switch," and `jumpToTab` already moves
the tab into the real target window if it isn't sitting there, so nothing
downstream needed to change at all. Applied and reinstalled the same night;
**not yet re-verified live**, since it landed after Aaron had gone to bed --
next thing to confirm is the exact repro above once he's back at the
keyboard.

**A native fallback that already existed.** Separately, Aaron asked whether
some existing macOS or Vivaldi menu item -- a History menu, maybe -- could
already get you to a routed tab without any of this custom machinery.
Researched rather than guessed: the History menu specifically does *not* do
this (double-clicking an entry reloads the *current* tab fresh; it doesn't
find or focus an existing open/hidden tab, so it'd create a duplicate rather
than jump to the original). But Vivaldi's **Quick Commands** (F2 / ⌘E) does
exactly what was being asked for: type part of a title or URL (optionally
prefixed with the `tab:` filter to search only open tabs), select it, and
Vivaldi switches straight to it -- including a tab currently parked in a
workspace with no window displaying it. Built-in, zero install, per
Vivaldi's own help docs -- not yet re-verified live on this exact build, but
worth documenting prominently regardless of anything else in this section:
it's a real, already-working fallback for anyone who doesn't want to
install anything at all. `Window → Other Workspaces and Tabs` and the Window
Panel are two more already-existing native paths to the same place.

**Reconsidering the Keyboard-Maestro-free approach.** The original plan for
tonight was narrower: research whether `chrome.commands` (a real Chrome/
Vivaldi extension's manifest-declared keyboard shortcut, intercepted at the
privileged browser-process level rather than routed through
`window.html`'s DOM -- the same precedence class as reserved shortcuts like
Cmd+T) could sidestep ⌥⌘J's confirmed `<webview>`-focus ceiling, in service
of Aaron's goal of open-sourcing this project without a paid tool as a hard
dependency. Research (Chrome's own `chrome.commands` docs, plus several
Vivaldi forum threads --
[77054](https://forum.vivaldi.net/topic/77054/keyboard-shortcuts-from-an-extension),
[31027](https://forum.vivaldi.net/topic/31027/keyboard-shortcuts-not-working-with-extensions),
[75247](https://forum.vivaldi.net/topic/75247/extensions-keyboard-shortcuts-don-t-work),
[69541](https://forum.vivaldi.net/topic/69541/guide-make-extension-keyboard-shortcuts-work-windows-10-11))
found two real constraints layered on top of each other: Chrome's own native
restriction that manifest-`"global": true` commands are limited to
`Ctrl+Shift+[0-9]`, *and* a long-standing, still-open Vivaldi-specific bug
(years of reports, Mac and Windows both) where extension commands in the
default ("In Vivaldi") scope often don't fire at all, with "switch to
Global scope in `vivaldi://extensions`" as the documented workaround --
leaving genuinely unknown (not documented anywhere found) whether Vivaldi's
own Global-scope toggle inherits Chrome's digit-only restriction or is more
permissive. Also confirmed by directly inspecting the installed app
(Vivaldi 8.1.4087.62): there's no editable `manifest.json` alongside
`main.html`/`window.html` the way this project's own injected scripts sit
there -- `main.html` is addressed via a `chrome-extension://` URL (a
component extension baked into the binary), but `strings` against
`resources.pak` found no plaintext manifest content, so "patch Vivaldi's own
internal manifest to add a `commands` key" was never actually an option,
just one that could be ruled out for certain rather than assumed.

Presented that research as a plan (build a small `extension/` to spike this
empirically). Aaron pushed back, and the pushback held up under scrutiny:
weighed properly, a custom unpacked extension is probably *more* adoption
friction than it first looked, not less. It needs Developer Mode enabled in
`vivaldi://extensions`, and Chromium then shows a "Disable Developer Mode
Extensions" warning on *every* browser startup, forever -- not a one-time
cost, and not suppressible short of an enterprise policy file. Layered on
top of the Vivaldi bug above, the actual payoff was genuinely uncertain even
before writing a line of code.

macOS's own **Shortcuts.app** sidesteps all of it, for free: a single "Get
Contents of URL" action against the same relay endpoint
(`http://127.0.0.1:8877/jump-last-routed`) the current Keyboard Maestro
macro already calls, with a keyboard shortcut assigned via the shortcut's
own Details pane. Because it hits the relay over plain HTTP, it never
touches Vivaldi's extension/keybinding stack at all -- the Vivaldi bug above
simply doesn't apply, and there's no `Ctrl+Shift+[0-9]`-style restriction,
since this was never a Chrome/Vivaldi "global command" in the API sense to
begin with. It registers as a genuine OS-level global hotkey, so it keeps
today's systemwide reach (works even when Vivaldi isn't frontmost) for free,
rather than as a fallback-only mode the way a non-global `chrome.commands`
shortcut would be. `relay/server.js` and `workspace-route-watcher.js` need
zero changes either way -- confirmed by re-reading `relay/server.js` in
full: it has no auth of any kind today (loopback-only binding is its entire
security boundary), so a `fetch()` from anywhere is exactly as privileged as
the `curl` call it replaces.

Revised recommendation, now reflected in `CLAUDE.md`'s "Triggering a jump
from outside Vivaldi" section: Shortcuts.app is the primary recommended
Keyboard-Maestro-free path; the `chrome.commands` extension (scaffolded at
`extension/manifest.json` + `extension/background.js`, still worth having
for anyone who'd rather stay entirely in-browser) is a documented
alternative with its empirical uncertainties stated plainly rather than
smoothed over; Keyboard Maestro keeps working unchanged for anyone who
already has it set up. Not yet done: actually verifying any of Shortcuts.app
(does the keyboard-triggered path flash the app open, or run silently?),
the extension (does it fire at all in either scope, and what does Vivaldi's
Global-scope UI actually accept?), or Quick Commands on this exact build --
all deferred until Aaron is back at the keyboard, consistent with this
project's standing rule of confirming live rather than assuming.

### Removed the in-page ⌥⌘J listener entirely (2026-08-09)

Setting up the Keyboard Maestro macro for the relay path (hotkey → curl
`/jump-last-routed`) raised an immediate question: `window-toast.js` still
had its own separate, in-page ⌥⌘J listener from earlier in the session (see
"Global ⌥⌘J" above). Binding the same combo in an external tool meant both
could now fire for a single keypress whenever Vivaldi's own chrome (not a
webview) had focus -- the one condition the in-page listener could ever
actually fire under. Flagged this as a real, if edge-case, risk rather than
just noise: two near-simultaneous `jumpToLastRoutedTab()` calls racing
against each other could both decide the target workspace has no window yet
and each create one, rather than one call creating it and the second
correctly finding what the first just made.

Aaron asked the sharper question directly: given the finding earlier this
session was that the in-page listener *never* fires in the one moment it's
actually needed (right after clicking a link, when a webview has focus),
and the relay-based triggers now cover every case unconditionally (including
that one), what was the remaining case for keeping it at all? None, on
reflection -- its "sometimes works" coverage (only while focus happens to be
on Vivaldi's own chrome, e.g. right after opening a tab or using the address
bar) was already a strict subset of what Shortcuts.app/the extension/
Keyboard Maestro now provide unconditionally. The one asymmetry worth
naming and then setting aside: the in-page listener didn't depend on the
relay process being up, since it messaged `main.html` directly via
`chrome.runtime.sendMessage` rather than going out over the network at all.
That's a real but narrow resilience margin -- covering only the already-rare
"relay happens to be down AND focus happens to be on Vivaldi's chrome, not a
page" intersection -- and not worth keeping the double-trigger race for.

Removed: `onKeydown` and its `keydown` listener registration from
`window-toast.js` (along with the now-unused `SHORTCUT_LABEL` constant and
the toast's "Click or ⌥⌘J to switch" wording, which becomes misleading once
the actual key binding lives entirely in user-chosen external configuration
rather than this project's own code), and the now-dead
`"vwh-jump-last-routed"` branch of `workspace-route-watcher.js`'s
`chrome.runtime.onMessage` listener that only that removed sender ever
targeted. The toast's click-to-jump behavior and the relay's own
`jumpLastRouted` path are both completely unaffected -- this only removed
the one redundant, narrowly-scoped, race-prone path to the same action.

### Externally-opened routed tabs now jump automatically instead of requiring a toast click (2026-08-10)

Aaron's request: when an external app launches a link that Vivaldi routes to
another workspace, he should land directly on that tab -- not have to
notice and click a toast first -- whether or not a window already exists for
the destination workspace, and with a new window created and assigned when
one doesn't.

The fifth case (`handleBackgroundTab`'s `wasOriginallyActive` branch,
covering tabs that were foreground/`active: true` at creation -- the signal
already confirmed to distinguish real external opens from cmd+click, see the
2026-08-08 "Distinguishing how a tab was opened" section) previously did one
of two things: raise the existing window if it was confirmed to already be
displaying the target workspace, or -- after the 2026-08-09 wrong-window bug
fix above -- fall through to the ordinary interactive "click to switch"
toast whenever it wasn't (including the fully windowless case). Both of
those still made the user act on a toast for anything other than the
already-displaying-window case.

Changed `handleBackgroundTab` to call `jumpToTab` directly for this branch
instead: the same function already used for a toast click and for the
relay's `jumpLastRouted`, which re-derives the real target window itself via
`findWindowDisplayingWorkspace(workspaceId)` (existing window → focus it;
none → create a blank window and assign it via the relay's
`activateWorkspaceViaMenu`, exactly mirroring `bridge/workspace-jump.js`'s
own two-branch decision) and moves/activates the tab there. This
incidentally subsumes the 2026-08-09 bug fix rather than needing it as a
special case: since `jumpToTab` always re-derives the target window fresh
from the workspace store instead of trusting wherever the tab happened to
land, there's no "wrong window" to mistakenly raise in the first place.

`jumpToTab` now also returns `created: true/false` so the resulting toast
can say which happened. Both outcomes remain purely informational (click
just dismisses -- the jump already happened by the time the toast appears):
`"raised-window"` ("Raised window with `<emoji>` `<name>`", unchanged
wording) when an existing window was focused, and a new `"created-window"`
variant ("Created window for `<emoji>` `<name>`") when none existed. If
`jumpToTab` itself fails (e.g. the relay is down and a new window/assignment
was needed), falls back to the ordinary interactive click-to-jump toast
rather than silently doing nothing.

This intentionally only changes the foreground-intent (externally-opened)
branch. Cmd+click and other genuinely-background routes (`wasOriginallyActive
=== false`) are unchanged and still show the interactive click-to-jump
toast -- Aaron's request was specifically about external-app opens, and an
automatic, un-asked-for window jump for a tab the user opened *without*
foreground intent would be a real regression (surprising a user who
deliberately opened something in the background).

### Reorganizing the README around three features, and a scripted live-testing session that found two real races (2026-08-12)

Aaron asked for the README reorganized around how *he* actually thinks about
this project -- three features, not two: (1) automatic jump for
externally-opened routed tabs, (2) toast + click-to-jump (or external
hotkey) for tabs routed from inside Vivaldi (cmd+click, or a new tab typed
into), (3) the CDP-based jump-to-named-workspace hotkey. Done in
`README.md`, including spelling out *why* feature 2's click-free jump has to
go through an external hotkey rather than in-page JS (the `<webview>`
focus-boundary ceiling documented above under "⌥⌘J's real ceiling").

While reviewing that reorg, a side comment surfaced a real question: does
typing a URL into a *fresh, blank* Cmd+T tab actually get routed at all,
given the 2026-08-08 finding that "Vivaldi doesn't apply workspace rules to
in-place navigation"? Aaron confirmed live experience: it behaves
differently for a blank tab than for retyping over an already-loaded page --
and described exactly the kind of inconsistent results ("usually correct,
but sometimes toasts the wrong thing, and sometimes stops toasting
altogether if I keep running tests") that this project's whole history has
been built on chasing down. He suggested scripting a repeatable test matrix
rather than continuing to rely on manual, hard-to-reproduce trials, and
offered that the results might also be useful for a Vivaldi bug report about
tabs going invisible when a window's workspace is silently reassigned.

**Methodology.** Rather than fragile fake-keystroke UI automation, the test
harness (`vwh-test-harness.js`, `stress-test.js` -- scratchpad, not checked
in) drove Vivaldi directly over the existing CDP connection (same technique
as `bridge/workspace-jump.js`): `chrome.windows.create`/`chrome.tabs.create`
to open a window with a Google tab, then `chrome.tabs.create` (blank,
active) followed by `chrome.tabs.update` to a target URL a beat later --
faithfully reproducing the real two-step "Cmd+T, then type a URL" shape
(tab exists before the URL does) that a one-shot `chrome.tabs.create({url})`
would not. Results were read two ways: `[VWH]`/`[VWH-toast]` console lines
captured live via CDP `Runtime.consoleAPICalled`, and -- more reliably --
the actual `#vwh-toast` DOM element's text, polled every 250ms across every
open window (including ones created mid-test). The DOM poll needed two
iterations to get right: text-diffing alone missed a real re-fire whose
text happened to match what was already showing (e.g. "Raised window with
Work" twice in a row reads as "no change"), and object-identity-diffing via
CDP's `objectId` was *also* unreliable, since CDP mints a fresh remote
handle on every single `Runtime.evaluate` call regardless of whether the
underlying DOM node persisted. What actually worked: tagging the element
itself with a random marker in `dataset` the first time it's seen, since
that marker only survives on the *same* DOM node -- a genuine
`dismissToast()` + `showToast()` replacement always gets a fresh one.

**Not actually a discovery -- Aaron corrected this (2026-08-13): it's a
known, fundamental Vivaldi invariant, not a surprising side effect.** A
workspace can only ever be bound to *one* window at a time, exclusively; all
tabs tagged with that workspace live together in whichever window currently
holds the binding. So assigning a workspace to a new window (via the
Window-menu click, same action `jumpToTab`/`workspace-jump.js` already use)
doesn't "physically relocate" tabs as some special case -- it's just what
the one-window-per-workspace binding *is*: the tabs were always going to be
wherever that binding currently points, and moving the binding moves them
because there both no other place for them to be and the workspace store
tracks a single (workspace, window) pair, not a list. Observed live across
several workspaces during testing (each one's tabs appeared in a
freshly-created window the moment this project's own code assigned it that
workspace) -- worth keeping in mind for future work on this project, but not
new information about Vivaldi, and not something to raise in a bug report.
(This also means the earlier mental model in this doc's own header comments
-- "a window can hold tabs from other workspaces too, hidden until
displayed" -- undersells how exclusive the binding is: it's not merely that
those tabs are hidden while inactive, it's that the *entire* workspace, not
just its visibility, belongs to one window at a time.)

**Bug 1 -- total silent drop when the target workspace already has a
window.** `checkWorkspaceTagThenHandle`'s skip condition (added
2026-08-08, see "⌥¬J's real ceiling" era fix above) was written for a world
where the foreground-intent branch only ever *passively* waited for either
Vivaldi's own native in-place reassignment or fell back to a click-to-jump
toast -- so deferring to `onWorkspaceStoreChanged` "just in case" was
harmless. That stopped being true on 2026-08-10, when the foreground-intent
branch started calling `jumpToTab` directly and unconditionally. Reproduced
live via `stress-test.js`: repeated iterations against the same
already-windowed target workspace showed the toast correctly firing once,
then going completely silent on a later iteration with no toast, no log
line, and (checked directly) no tab movement at all -- the routed tab was
simply abandoned wherever it happened to be created. Root cause: the skip
condition doesn't verify that `onWorkspaceStoreChanged` will actually fire
for this tab -- it only checks "was a tab just made active in the currently
focused window," which is true for essentially every foreground-intent
routed tab, not just ones genuinely headed for a native in-place
reassignment. When the target workspace already has a window elsewhere,
`jumpToTab`'s correct action (just focus that window) never touches the
workspace store at all -- so `onWorkspaceStoreChanged` was never going to
fire, and the skip left nothing to catch the tab.

**Bug 2 -- a spurious duplicate toast overwriting the correct one.**
Reproduced live via the toast-DOM trace: `jumpToTab`'s "create window"
branch correctly showed `"Created window for 🤓 Tech"`, but ~870ms later a
second, informational `"foreground-switch"` toast fired for the same
window and silently replaced it (`window-toast.js`'s `showToast` always
calls `dismissToast()` first). Root cause: `chrome.windows.create({})`
gives the new window a default blank tab, created `active: true` -- which
satisfies `onWorkspaceStoreChanged`'s `recentActiveTabWindows` correlation
just as well as a genuine routed tab would. Moments later, `jumpToTab`
assigns the target workspace to that same new window (via
`requestActivateWorkspace`), which is a real workspace-store change --
`onWorkspaceStoreChanged` can't tell that change apart from Vivaldi natively
reassigning some pre-existing foreground window, so it fires its own
(wrong, and now duplicate) toast on top of `jumpToTab`'s already-correct
one.

**Fix**, in `injected/workspace-route-watcher.js`:
- `checkWorkspaceTagThenHandle` now looks up `wasOriginallyActive` (the same
  lookup `handleBackgroundTab` already does) and, for foreground-intent
  tabs, calls `handleBackgroundTab` directly every time rather than ever
  deferring -- `jumpToTab` resolves the correct outcome deterministically
  regardless of what Vivaldi natively does, so there's nothing left to wait
  for. The original skip is kept, unchanged, for background (cmd+click)
  tabs, where the underlying 2026-08-08 regression it was fixing (a
  windowless-target background tab also never leaving the focused window)
  is still real.
- A new `windowsCreatedByJumpToTab` set (bounded cleanup, same pattern as
  `recentlyHandledTabIds`) is populated the instant `jumpToTab` creates a
  window, and checked by `onWorkspaceStoreChanged` before it fires anything
  -- a store change on a window we just created ourselves is `jumpToTab`
  finishing its own job, not a native reassignment to report on.

**Verification.** Re-ran the same `stress-test.js` matrix post-fix (4
consecutive iterations against an already-windowed target): every iteration
now produces exactly one correctly-worded toast, no silent drops, no
duplicates -- confirmed via the corrected DOM-marker trace. The "create new
window" path (Bug 2) was directly reproduced and root-caused pre-fix but not
re-triggered live post-fix, since doing so again would have required
disrupting more of Aaron's real, already-correctly-relocated workspace tabs
without a fresh windowless-but-routable target left to test against
safely -- confidence there rests on the fix directly targeting the
confirmed mechanism (the new window's default tab's false correlation),
not on a second live repro.

**One accounting gap, disclosed rather than papered over:** a single
pre-existing tab (a `google.com` tab tagged to the Claude workspace, present
in the very first state snapshot taken before any testing began) could not
be found in the final state, and its loss can't be pinpointed to a specific
step among everything that happened across this session (repeated
window/tab creation and removal, plus a full Vivaldi restart to load the
fix). A fresh window was created and assigned to Claude workspace with
claude.ai loaded, to leave that workspace in a sane state, but this is a
reconstruction, not a recovery -- the original tab's content (apparently
just a bare `google.com` load, nothing workspace-relevant) is gone. Worth
keeping in mind as a caution for how casually this project's own testing
tools reach into real browser state.

### Diagnosing a "move tab to workspace" bug, and a Feature 4 workaround (2026-08-13)

Aaron reported, unprompted by any of this project's own changes: much of the
time, Vivaldi won't let him move a tab to another workspace, via either the
keyboard shortcut (`Ctrl+Shift+<N>`) or the tab's right-click → Move menu.
Restarting Vivaldi (both normally and via the debug launcher) didn't fix it.
He explicitly flagged he might be about to walk away from the computer and
asked Claude to work it out solo -- a real test of the live-testing
methodology this project has leaned on throughout, without anyone watching
to sanity-check each step.

**Investigation.** Checked `Preferences` and `log show` for corruption or
crashes first -- clean, nothing unusual in the workspace list or link
routes. Then reproduced live: created a disposable test tab in a fresh
window, sent the real `Ctrl+Shift+3` shortcut via `osascript`/System Events
(not a JS API call -- the whole point was testing the actual native path),
targeting "Tech," a workspace that already had an existing window (to rule
out a windowless-target-specific explanation). Result: complete no-op -- no
`vivExtData` change, no window move, nothing. Sanity-checked that the
automation itself was reaching Vivaldi correctly by sending Cmd+T through
the identical path and confirming it worked fine, so the failure wasn't an
artifact of the test method. Then reproduced the same failure through the
*right-click context menu* specifically, which took real effort: Chromium's
context menus aren't cleanly exposed as standard `AXMenu`/`AXMenuItem`
accessibility elements, and pixel-coordinate clicking a submenu proved
unreliable (a click landed on "Move" but visibly failed to open its
submenu, confirmed via screenshot). What worked: `perform action
"AXShowMenu"` on the tab's own accessibility element to open the menu
non-destructively, then plain arrow-key + Return navigation once it was
open -- far more robust than coordinates for a menu whose exact pixel
layout might shift.

**Ruling out this project.** Temporarily reverted `main.html`/`window.html`
to their pre-`install.sh` originals (the `.vwh.bak` files `install.sh`
itself creates), fully restarted Vivaldi, and reproduced the identical
failure with every one of this project's own injected scripts completely
absent. Restored the patched versions and restarted again afterward. This
is a genuine upstream Vivaldi bug, not anything caused by
`workspace-route-watcher.js`/`window-toast.js`.

**Prior art search.** Found two related Vivaldi forum threads --
[Moving Tab to workspace bug](https://forum.vivaldi.net/topic/115637/moving-tab-to-workspace-bug)
and [Keyboard shortcut: Move tab to workspace](https://forum.vivaldi.net/topic/95155/keyboard-shortcut-move-tab-to-workspace)
-- but neither matches: the first describes the move *succeeding* (tab
visibly changes workspace) but Vivaldi's own window not following/switching
to show it, a milder and clearly different bug from a complete no-op with
zero effect. Wrote Aaron a fresh, standalone bug-report writeup (steps to
reproduce, expected vs. actual, version info) for him to post himself,
deliberately omitting any mention of this project's own scripts per his
request -- he already knows independently that this bug predates any of
this project's changes, and a bug report is clearer without an unrelated
tangent about a third-party browser extension.

**Feature 4: reimplementing the action ourselves, externally-triggered.**
Aaron's own suggestion once the bug was confirmed: since Vivaldi's native
mechanism is broken and this project already has an established
relay-based path for triggering browser actions from an external hotkey
(Feature 2's `jump-last-routed` endpoint), add a second endpoint that does
the same thing Vivaldi's broken shortcut was supposed to -- move whatever
tab(s) are currently selected to a named workspace -- bindable to
`Ctrl+Shift+<N>` via Keyboard Maestro in place of the broken native
shortcut.

Implementation, in `injected/workspace-route-watcher.js`: extracted
`jumpToTab`'s "find the window for this workspace, or create and assign one
if none exists" logic into a shared `resolveOrCreateWindowForWorkspace`
helper (no behavior change for `jumpToTab` itself, just deduplication), then
built `moveSelectedTabsToWorkspace(workspaceName)` on top of it --
`chrome.tabs.query({windowId, highlighted:true})` on the focused window
naturally covers "just the active tab" and "a cmd+click multi-selection"
with the same code (both read `highlighted:true`), moves them all to the
resolved target window in one `chrome.tabs.move` call, and shows a new
`"moved-tabs"` toast. `relay/server.js` gained a matching
`/move-selected-tabs-to-workspace?workspace=<name>` endpoint, factored
through a new shared `sendBrowserRequest` helper (also now used by the
pre-existing `/jump-last-routed`).

Caught one latent bug while wiring this up, not yet triggered in practice
but real: the relay's outer HTTP `REQUEST_TIMEOUT_MS` was 3000ms, shorter
than the *injected script's own* 5000ms budget for the `activateWorkspace`
round-trip it needs when creating a new window. This new endpoint's
create-window path would have hit that mismatch immediately (a spurious
`TIMEOUT` response while the browser side was still working and about to
succeed a moment later) -- bumped to 8000ms, which also quietly fixes the
same pre-existing latent risk for `/jump-last-routed`'s own create-window
case.

### Feature 4 live-testing found real bugs: tab stacks, silently-swallowed API errors, a settle race (2026-08-13, later)

Aaron ran a long, methodical series of live trials against the freshly-added
Feature 4 -- moving real tab stacks of YouTube videos between workspaces,
deliberately varying conditions (grouped vs. ungrouped tabs, target
workspace already open vs. not, moving a single stray tab, moving back in
the reverse direction) and reporting exact JSON responses alongside what
actually happened on screen. This was all done solo, actively at the
keyboard -- a different mode from earlier sessions where Claude drove a
scripted test harness while Aaron was away, and Claude deliberately did not
run its own live automation against the browser this time since Aaron was
mid-session with it.

The trials surfaced a consistent, damning pattern: responses reporting
`{"ok":true, "tabCount":N, ...}` for moves where the tab(s) demonstrably
did *not* land correctly -- sometimes staying in the original window,
sometimes disappearing from the tab strip while their *content* remained
reachable (a "ghost tab": visiting the URL directly, or landing on it via
Ctrl+J/MRU, showed the page, but there was no corresponding tab-strip entry
at all, in either "tabs on top" or classic layout), sometimes producing a
`TIMEOUT` after a long delay with the tab already gone from its origin but
not present anywhere else identifiable. All of the original tabs were part
of a tab stack (Vivaldi auto-groups cmd+click-from-a-video-page tabs into
one, per Aaron's settings).

Root-caused two distinct, compounding bugs in `moveSelectedTabsToWorkspace`
and the `resolveOrCreateWindowForWorkspace` helper it's built on:

1. **Every `chrome.*` callback in this code path silently swallowed API
   errors.** The `new Promise((resolve) => chrome.foo(..., resolve))`
   pattern used throughout this file resolves the promise the moment the
   callback fires, regardless of whether `chrome.runtime.lastError` was
   set -- so a failed `chrome.tabs.move` (which is exactly what Chrome's
   extension API can do for a tab that's still part of a group when you try
   to move it to a different window; there's no cross-window equivalent of
   `chrome.tabGroups.move`, which only repositions a group *within* one
   window) still resolved as if it had succeeded, and the function's own
   `{ok:true}` was reporting on nothing more than "the callback fired," not
   "the tab actually moved." This fully explains the `{"ok":true}`-but-
   nothing-happened trials. Fixed with a new `callChrome(obj, method,
   ...args)` helper that checks `chrome.runtime.lastError` and rejects if
   set, used for every write operation in `moveSelectedTabsToWorkspace` and
   `jumpToTab`'s own tab move.
2. **Grouped/stacked tabs need ungrouping before a cross-window move.**
   Confirmed via (1) above that this was a real, distinct failure mode, not
   just noise: added an explicit `chrome.tabs.ungroup` step (checked via
   the same `callChrome` helper) for any selected tab whose `groupId` isn't
   -1, immediately before the `chrome.tabs.move` call. A moved tab now
   always arrives at its destination as a standalone tab, not still
   stacked -- there's no API-level way to preserve the stack across a
   window boundary at all, so this is the correct behavior, not a
   workaround for a temporary limitation.

A third fix addresses the "ghost tab" pattern specifically (content
reachable, no tab-strip entry), which persisted even for a single,
never-grouped tab (the trial with a lone `google.com` tab already sitting
in the destination workspace): `resolveOrCreateWindowForWorkspace`'s
create-a-new-window branch now waits 500ms *after* `requestActivateWorkspace`
returns before the caller is allowed to touch the new window at all. Theory,
not yet independently re-confirmed via a fresh live trial (Aaron was
mid-session; Claude fixed based on the evidence already gathered rather than
resuming its own testing on top of his): assigning a workspace to a window
isn't just a label change -- per the one-window-per-workspace exclusivity
documented above, Vivaldi itself moves that workspace's own already-tagged
tabs into the window as a side effect of the menu click, and that
reconciliation was still in flight when `moveSelectedTabsToWorkspace`'s own
`chrome.tabs.move` call raced in immediately afterward. This may turn out to
be the same underlying class of Vivaldi flakiness as the already-reported
"move tab to workspace" bug, just triggered from a different angle (a
freshly-created window rather than a pre-existing one) -- worth watching
whether Aaron's further testing still finds ghost tabs even with the delay,
which would point to genuinely irreducible Vivaldi-side flakiness rather
than a pure timing race fixable from this side.

Separately noted but out of scope for this project entirely -- pure native
Vivaldi/OS behavior this code never touches: Cmd+W and MRU-tab extensions
sometimes recall a tab from a window whose workspace got silently replaced;
removing a tab from a stack via its own UI sometimes doesn't respond at all.
Both are exactly the kind of flakiness that motivated Aaron's planned bug
report in the first place, just not this specific one.

Also added to the README per Aaron's report: first use of Feature 4 prompts
for an Accessibility/Automation permission grant (Node controlling System
Events/Vivaldi) the first time the relay actually needs to run
`activateWorkspaceViaMenu` -- previously undocumented, since Feature 3's
bridge script triggers the equivalent prompt for a different process
(Keyboard Maestro Engine) and nobody had hit Feature 4's own first-run case
yet before now.

### The "ghost tab" explained: a leftover default tab, not a rendering bug (2026-08-13, still later)

Aaron restarted Vivaldi to pick up the three fixes above and immediately
retested with a single, never-grouped tab (an Atlantic article) -- ruling
out tab stacks as the explanation this time. Reported the same symptom as
before, with a screenshot: moved the tab to "Home," a new window opened
correctly assigned to that workspace, the *content* pane showed the
Atlantic article -- but the only tab-strip entry visible read "Blank Page,"
with an unexplained "1" badge and a thin progress-bar-like line under it.
Separately, back in the *origin* window, closing things eventually surfaced
an old YouTube tab from an earlier trial with -- again -- no tab-strip entry
for it at all.

Re-reading the screenshot description against the code rather than assuming
this was still the same unexplained rendering bug: `resolveOrCreateWindowForWorkspace`'s
create-branch calls `chrome.windows.create({})`, which always gives the new
window its own default blank/startpage tab -- and neither it nor its
callers (`jumpToTab`, `moveSelectedTabsToWorkspace`) ever cleaned that tab
up. So the destination window always ended up with *two* tabs: the
leftover default one, and the real moved-in one. This had been true since
Feature 4 was first written, and was even visible in Claude's own earlier
test sessions (a stray `chrome://vivaldi-webui/startpage` tab that had to
be manually deleted after each successful create-window test) -- just
misfiled as test-harness cleanup rather than recognized as a real, shipped
bug. The likely resolution of the "Blank Page" mystery: that generic label
*is* the leftover default tab, sitting there literally, while the real
moved tab (the one with an actual page and title) is the one that's
missing or misrendered from the strip -- not a single tab with a confused
identity, but two real tabs where only one is showing correctly.

Fix: `resolveOrCreateWindowForWorkspace` now captures the new window's
default tab id right after creating it (via a `chrome.tabs.query` -- the
`chrome.windows.create` callback's own return value doesn't reliably
include a populated `tabs` array), returns it alongside `windowId`/
`created`, and both callers close it (via a new `closeDefaultTabIfSafe`
helper, guarded so it only ever fires once the window has more than one
tab -- never leaving the window empty/auto-closed if the real move
somehow failed) once their own tab move has landed.

This does not explain the *second* symptom (an old tab resurfacing with no
tab-strip entry in the *origin* window after the moved tab left) -- that one
matches the "Cmd+W recalls a tab from a workspace-replaced window" and
"MRU extensions surfacing old tabs" native quirks Aaron already flagged as
out of scope for this project, and is left as likely the same class of
native Vivaldi flakiness rather than something caused by this code, which
never touches the origin window at all after a successful move.

Not yet independently re-confirmed live by Claude (Aaron was actively
testing solo again); reinstalled and pushed based on the evidence and
screenshot already provided, same pattern as the previous fix round.

### The real cause and fix: chrome.tabs.move itself is what's broken, not a race (2026-08-13, still later)

Aaron restarted, retested with a single plain tab again, and the exact same
symptom recurred: content visible, no tab-strip entry, and this time an
additional, worse detail -- pressing Ctrl+Tab moved focus to a *different*
tab with no way back to the one just moved. The default-tab fix hadn't
touched the actual bug; it just wasn't the whole story. Aaron gave explicit
permission for Claude to restart Vivaldi via the debug launcher and
diagnose live from here (a departure from the last two rounds, where Claude
deliberately avoided touching Aaron's active session) -- and this is where
scripted CDP diagnosis earned its keep over guessing from screenshots alone.

Reproduced directly: created a disposable tab, called the real
`/move-selected-tabs-to-workspace` endpoint targeting a windowless
workspace ("News"), confirmed the response (`{"ok":true, ...}`), then
inspected the destination window's *actual* tab data via
`chrome.windows.get({populate:true})` -- both tabs completely correct: real
titles ("Example Domain"), `active:true`/`highlighted:true` on the moved
one, no lingering default tab (that fix *was* working), `groupId:-1`,
nothing anomalous at the data level at all. Then screenshotted the actual
window: the tab strip showed exactly one entry ("Blank Page" -- the
window's other, pre-existing tab), with the moved tab's content on screen
under no visible tab at all. Confirmed this wasn't a timing issue: waited,
re-activated the tab via the API (content correctly reappeared, strip still
showed nothing for it), resized the window by 40px and back to force a
layout reflow (no change), and reproduced Aaron's own Ctrl+Tab finding
directly -- cycling landed on "Blank Page" and pressing it again did *not*
cycle back, even though `chrome.tabs.query` still reported both tabs
present and correctly ordered. The tab was, by every measure, permanently
orphaned from Vivaldi's own tab-strip UI -- not a rendering lag, a
genuine failure to register the tab at all.

One more live experiment settled it: instead of `chrome.tabs.move`,
recreated the same tab via `chrome.tabs.create({windowId, url, active:true})`
followed by `chrome.tabs.remove()` on the original. Screenshotted again --
the new tab appeared in the strip immediately, correctly labeled, correctly
selected, no ghost. Repeated end-to-end through the real
`/move-selected-tabs-to-workspace` endpoint (not manual CDP calls) with a
Wikipedia test tab moved into a freshly-created "Work" window: the strip
correctly showed all three tabs (two pre-existing real ones plus the new
one, properly selected), with no leftover default tab either -- both fixes
working together, confirmed via screenshot.

**Conclusion**: `chrome.tabs.move` to a different window is itself
unreliable in this Vivaldi build -- not a race against workspace-assignment
side effects (the earlier 500ms settle-delay theory), and not specific to
tab stacks (the ungroup fix was real and worth keeping for cleanliness, but
wasn't the actual cause of the ghost-tab symptom). `chrome.tabs.create`
followed by `chrome.tabs.remove` on the original goes through Vivaldi's
ordinary tab-creation path instead -- the same one a real Cmd+T uses, which
was never in question -- and was confirmed live, repeatedly, to render
correctly every time in the exact scenario that broke with `move`.

Implementation, in `injected/workspace-route-watcher.js`: new
`recreateTabInWindow(tab, windowId, active)` helper, used by both
`jumpToTab` (recreating the single routed tab when it needs to cross into a
different window) and `moveSelectedTabsToWorkspace` (recreating each
selected tab in turn, each keeping its own original `active` state so
whichever one was focused stays focused). The now-unnecessary
`chrome.tabs.ungroup` step was removed along with it -- recreating never
touches the original tab's group membership, so there's nothing left to
ungroup.

**Deliberate, disclosed trade-off**: recreating a tab instead of moving it
loses that tab's own back/forward navigation history and any in-page JS
state (unsaved form input, scroll position beyond what the URL itself
encodes). Accepted as clearly the lesser cost against a tab that's
permanently unreachable through any UI interaction at all. Documented in
the README's Feature 4 section.

Also shortened informational toast durations (`INFORMATIONAL_TOAST_DURATION_MS`,
2500ms vs. the interactive "route" toast's 8000ms) per separate feedback
from Aaron in the same message: none of the informational variants need to
stay on screen long enough to click, since none of them are click-required,
and the "foreground-switch" one in particular was lingering for 8 seconds
even when triggered by Aaron's own deliberate manual `Ctrl+<N>` workspace
switch (a known, not-fully-fixable false-positive in
`onWorkspaceStoreChanged`'s correlation heuristic -- there's no way to
detect "the user just pressed a native shortcut" from injected page JS, the
same category of ceiling as the removed in-page ⌥⌘J listener). Shortening
the duration doesn't eliminate the false trigger, but makes it far less
disruptive when it happens.

### The pin/unpin ghost-tab trick didn't reproduce for Claude; a real tab-stacking side effect did (2026-08-14)

Aaron reported a promising-sounding discovery: pinning then unpinning a
ghost tab made it reappear in the tab strip. Tested live, twice -- once via
the raw `chrome.tabs.update({pinned:...})` API, once via a genuine `Cmd+P`
keyboard shortcut (in case the native UI action did something the API call
didn't) -- against a freshly-created ghost tab (the same `chrome.tabs.move`
repro used throughout the day). Neither reproduced it; the tab stayed
invisible through the full pin-then-unpin cycle both times. Aaron then
clarified the tab he'd fixed wasn't from a move at all -- just a phantom he
noticed sitting in a window already, cause unknown. Given production code
no longer uses `chrome.tabs.move` at all (the prior fix already sidesteps
this bug entirely), further chasing this specific repro wasn't worth it;
noted as a general manual recovery trick worth knowing about for whatever
native ghost-tab cases still exist (e.g. the Cmd+W/MRU one), not something
to build into the code.

This session also hit real tooling instability -- several `Bash` tool calls
came back reporting "interrupted by user" when Aaron was, by his own
account, not even at the computer for one of them. Never resolved; worth
knowing this can happen and isn't necessarily a real interruption. One
genuine mistake happened during the confusion: a stray `Cmd+P` (meant for
Vivaldi) landed in VS Code instead because Claude sent it without
re-activating Vivaldi first, opening VS Code's Quick Open dialog. Escaped
out of it without further incident, but it's a reminder to always
re-activate the target application immediately before *each* synthetic
keystroke in a sequence, not just the first one -- focus can move between
steps for reasons outside the automation's control.

Aaron then separately reported Feature 4 itself working correctly (the
recreate-based fix holding up), but with a new side effect: the destination
window's existing tab and the newly-moved tab end up in a Vivaldi tab
stack together. Reproduced live and root-caused precisely: Vivaldi's tab
stacks are its own proprietary feature, tracked via a `group` UUID inside
`vivExtData` -- a field completely separate from Chrome's standard
`groupId`/`tabGroups` API (which stays `-1` throughout). This explains why
the tab-stacks fix from earlier in the day (`chrome.tabs.ungroup` on
grouped tabs) never actually did anything useful for real Vivaldi
stacks -- it was checking the wrong field the whole time. Confirmed there's
no extension-API path to touch this at all: `chrome.tabs.update()` accepts
a `vivExtData` parameter without error but silently ignores it (the
returned tab still shows the old value), and `chrome.tabs` only exposes
`group`/`ungroup`, both operating on the Chrome-standard `groupId`.

Decisive test: reproduced the exact same stacking via a **genuine `Cmd+T`**
keystroke (not any of this project's code at all) into the same
single-tab window -- the manually-created tab got tagged with the exact
same `group` UUID as the tab moved in via `recreateTabInWindow`. This is
Aaron's own "automatically create tab stacks" Vivaldi setting reacting to
*any* new tab landing in a window that already has exactly one, not
something this project's code is doing or can prevent. No code fix exists
or is being pursued; documented as expected behavior tied to that Vivaldi
setting, with the practical takeaway that disabling the setting (if
unwanted) is a Vivaldi-side choice, not something Feature 4 can control
independently per-move.

**A real mistake, disclosed**: while cleaning up test tabs at the end of
this investigation, closed a tab believed to be Claude's own test artifact
based on a quick glance, without verifying carefully enough first --
turned out to be one of Aaron's real tabs (`duckduckgo.com`, tagged to his
Home workspace), misidentified because a same-session test tab happened to
share superficial similarity. Caught by re-examining the evidence
(the tab's `parent_ext_id` matched other tabs already confirmed real
across the whole session, not anything Claude's own scripts had created)
immediately after deleting it, before doing anything else. Recovered fully
and exactly via `chrome.sessions.getRecentlyClosed()` +
`chrome.sessions.restore()` -- found the matching entry by its unchanged
`ext_id`, restored it, confirmed it came back with the identical
`vivExtData` (same `ext_id`, same `workspaceId`). No data lost, but the
near-miss is worth remembering: verify a tab's actual origin (cross-check
`ext_id`/`vivExtData` against tabs already confirmed created this session)
before deleting anything during live testing, not just a plausible-looking
guess from a URL glanced at in a list.

### Re-testing the native "move tab to workspace" bug in Vivaldi Snapshot: still broken (2026-08-13)

Aaron tried the native "Move Active Tab to Workspace" action in a freshly
installed Vivaldi Snapshot (8.2.4129.3, newer than the 8.1.4087.64 stable
build the original bug report was filed against) and it appeared to work,
raising the question of whether the upstream bug had been fixed and
Feature 4 was no longer needed. Since the fresh Snapshot install was
explicitly disposable ("just installed... use the main version... without
worrying about interfering with anything of mine"), tested directly
against it rather than through an isolated throwaway profile (an isolated
`--user-data-dir` instance was tried first, out of caution, before Aaron
said the real one was fine to use -- abandoned after discovering a real
hazard: with two processes both literally named "Vivaldi Snapshot",
several System Events lookups meant to be scoped to the throwaway
instance by PID/window-title instead silently resolved to Aaron's real
browser windows. Screen-coordinate `click at {x,y}` stayed reliable, since
it hit-tests whatever is actually on screen rather than resolving a
process/window reference by name -- but any named-lookup automation
across two same-named processes is unsafe and shouldn't be attempted
again without ruling out that ambiguity first).

Found Aaron's actual keybinding for the relevant commands by reading his
real `Preferences` JSON directly (`vivaldi.actions[0].COMMAND_WORKSPACE_MOVE_TABS_TO_1/2`)
rather than assuming Vivaldi's documented defaults, since he'd mentioned his
mappings weren't stock: both were in fact still `ctrl+shift+1`/`ctrl+shift+2`.
Relaunched the real Snapshot with `--remote-debugging-port=9222` (a normal
quit + relaunch, done with Aaron's explicit go-ahead since the profile was
disposable), created a fresh test tab in the non-focused workspace via
`chrome.tabs.create`, confirmed its `vivExtData.workspaceId` via CDP, then
tried moving it two different ways:

- Synthetic keystroke via System Events, twice (`keystroke "1" using
  {control down, shift down}`, then `key code 18 using {...}` in case the
  first didn't match Vivaldi's accelerator matching) -- no change.
- Asked Aaron to do it himself, live, both via the real keyboard shortcut
  and via the tab's right-click → Move → workspace menu -- **"sigh neither
  worked"**.

Checked the tab's `vivExtData.workspaceId` via CDP immediately after: still
tagged to its original workspace, unchanged. So the bug is confirmed still
present in this newer Snapshot build via an authoritative real-user test on
both input paths, not just synthetic automation -- Aaron's initial
impression of a fix was very likely a fluke or a mix-up with some other
action, not evidence of an upstream fix. Feature 4 remains necessary;
no script-interference testing was done since the premise it was
conditioned on didn't hold.

### Vivaldi 8.3: native moves and native workspace assignment replace the old workarounds (2026-12-06)

Trigger: moving a `washington.edu` tab from Work to Tech put it back in
Work. On 8.3.4191.52 Vivaldi ignores `ignoreLinkRouting`, so the
recreated tab was routed back by the `washington.edu -> Work` rule. Also
broken in Vivaldi's own UI (Aaron confirmed: right-click a `uw.edu` link
in Tech, Open Link in Workspace → Home, it lands in Work); reported
upstream, see `vivaldi-bug-report re ignoreLinkRouting ignored.md`.

What replaced what, all found by reading `bundle.js` and confirmed live
over CDP:
- **Moving tabs:** `vivaldi.tabsPrivate.move({tabIds, target: "last",
  windowId, workspaceId, tweaks: ["do-not-reparent", "allow-pin-mix",
  "ungroup"]})` instead of recreating. Real move, keeps history, gets the
  workspace tag. This also explains the 2026-08-13 ghost tab properly:
  `chrome.tabs.move` never sets `vivExtData.workspaceId`, and a workspace
  window's tab strip only shows tabs tagged with its workspace.
- **Assigning a new window:** `PageActions.setActiveWorkspace(windowId,
  workspaceId)` instead of the AppleScript Window-menu click. The "no
  assignment API" conclusion near the top of this doc only looked at the
  read-only workspace store; the setter lives in the PageActions module.
- **Stacks** are real Chrome tab groups since 8.3, so a whole selected
  stack is rebuilt at the destination; a single focused tab in a stack
  moves alone.

Details in CLAUDE.md's "Native tab moves via `vivaldi.tabsPrivate.move`"
section. The old paths stay as fallbacks.

### Source window selects the tab below a moved one (2026-12-16)

Per Aaron: after a move, the source window should show the tab that sat
just below the moved tab, or its last tab if the moved tab was at the
bottom, rather than whatever Vivaldi's own "after closing a tab" rule
picks. `pickSuccessorTab` (`workspace-route-watcher.js`) works this out
before the move, from the original layout: the first remaining tab below
the bottom-most moved tab, counting only tabs of the workspace the window
is showing (tabs of windowless workspaces can sit hidden in the same
window, and activating one would switch the window's workspace).
`moveTabsToWorkspace` activates it after the move, only if a moved tab
was the active one. Not yet confirmed live.
