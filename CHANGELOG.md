# Changelog

Tagged releases and their generated change lists are available on the
[GitHub releases page](https://github.com/mikro-design/super-herdr/releases).
The notes below retain upgrade and security information that should not be
inferred from commit titles alone.

## 0.7.38

- Added a sandboxed browser preview of a development server running on a
  target, after a dedicated threat model (`REMOTE_PREVIEW.md`). A preview
  needs an explicit, expiring grant naming one configured loopback port on
  one target; the daemon relays the response itself, stripping cookies and
  refusing redirects, and renders it in a sandboxed frame that can never
  carry the paired device's own session cookie back to this daemon.
- Added a shared display order for sessions within a target, workspaces
  within a session, and panes within a workspace. The order is owned by the
  daemon and broadcast to every connected client, not kept as a private
  per-device preference, so reordering a row in the TUI sidebar or the
  browser sidebar updates both. A newly discovered row is placed after the
  ones with a stored position, in its own natural order.

## 0.7.37

- The sidebar diagram's pane boxes now show the agent's own status word
  (e.g. `working`, `blocked`, `idle`), not just a glyph, so the diagram
  reflects what an agent is actually doing rather than only whether it needs
  you. The connector between a target and its workspace boxes is also down
  to a single row, condensing the diagram.

## 0.7.36

- The sidebar diagram added in 0.7.35 now draws as bordered boxes connected
  by arrows — one box per workspace, listing its panes, with the border
  turning red when something inside needs attention — rather than the plain
  indented tree it shipped with.

## 0.7.35

- The sidebar can show a diagram instead of its two lists: one tree of
  target → workspace → pane, with attention state shown in place on each
  pane rather than requiring a second "waiting now" list to cross-reference
  against it. Toggle it with `^]m`; the two-panel list stays the default.

## 0.7.34

- Fixed shell history recall and arrow keys misbehaving in a pane reached over
  real latency. The TUI reassembled a multi-byte escape sequence like Up or
  Left correctly, then forwarded it to the pane one byte at a time, so the
  target's own shell could see a bare Escape before the rest of the sequence
  arrived. A reassembled sequence is now sent as the single message it always
  was.
- A paired device can be woken by an agent needing you even with its browser
  closed. Enabling "Notify when closed" registers a service worker and a Web
  Push subscription; the push itself carries no payload, so the push service
  only ever learns that a wake happened, never for which agent or what it
  needs. The woken service worker asks this daemon directly, over the same
  authenticated connection every other request uses, what to show.
- Pane borders show the name Herdr reports, so a pane reads as
  `stil_utils-llm · w1C:p1` rather than `w1C:p1`. Both, because they answer
  different questions: the name is how you know which pane you are looking at,
  the identifier is what you type to act on it. A border too narrow for the
  pair keeps the name. (#63, thanks @rbarzic)
- Fixed the command palette finding nothing for a query with a space in it.
  `pul sdr` missed the `pulsar-sdr` workspace, because the space was matched as
  a character rather than read as a separator. Terms now match independently and
  in any order, and all of them must match. (#62, thanks @rbarzic)

## Unreleased

- A paired device's identity is now an id the daemon mints, not the name a
  browser guessed. Two phones may share a label, so pairing can never fail
  because of one — which is what happened when an interrupted pairing left a
  device called `phone` behind and every retry was refused for the name it
  held. `device list` shows the id, `device remove` takes it, and a label still
  works when exactly one device wears it. Devices paired before this have no id
  and are revoked by their label, as before.

## 0.7.33

- Taking control of a pane is no longer a step of its own. Typing a line,
  tapping a quick reply or a terminal key asks for the lease and then does the
  thing you asked for — the action is the intent, and being made to state it
  twice was ceremony. The input-safety rule is unchanged: an observer still
  sends no input, it just asks for the lease instead of being refused.
- A pane another client is using is never taken by somebody starting to type.
  The new `only_if_free` form of `pane.take_control` leaves the holder entirely
  alone — no downgrade, no resize, no route reopened under their keystrokes —
  and answers the asker with observation. Taking it from them stays a deliberate
  button, which now says that is what it does.

## 0.7.32

- Pairing no longer asks anybody to name their device. The browser reports what
  kind of device it is and the daemon makes that unique, so a second phone is
  named `phone 2` instead of being refused with "choose a different device name
  and try this code again" — a naming conflict this program invented and then
  handed to somebody holding a live pairing code.
- A pairing request that never comes back no longer claims the bridge could not
  be reached. The page itself arrived over that same connection, so an
  unreachable bridge is the least likely explanation and was the first one
  chased. It now names what failed and points at `/_bridge/health`, which
  separates a bridge that is down from a daemon that did not answer.

## 0.7.31

- Fixed quick replies and terminal keys doing nothing on a phone — a regression
  introduced by 0.7.28's attempt at the same bug. That change answered
  `pointerup` and suppressed the click behind it, which fixes the case where iOS
  withholds the click and breaks the case where the browser decides a finger
  moved: a pointer it treats as a pan is cancelled and delivers no `pointerup`
  at all, so nothing fired. On a phone every finger moves a little. Taps now act
  on whichever of the two events arrives first, with the gesture itself telling a
  duplicate from a cancelled one, so neither browser behaviour can leave a
  control dead. Nothing is prevented on `pointerdown` any more — a soft keyboard
  that opens when it should not is an annoyance, and a button that does nothing
  is not.

- `doctor` now answers "can my phone reach me right now". A bridge route exists
  only while a daemon holds one open — the route identifier is made fresh at
  start and never written down — so a paired device whose daemon is not running
  reaches the bridge's pairing page and can get no further, which from the phone
  is indistinguishable from the client being broken. The new `pairing/reachable`
  check says so in one line, and names the remedy. It warns only when a device
  is actually paired; nothing paired and nothing running is somebody who has not
  started yet.

## 0.7.30

No functional change. Dependency updates — clap 4.6.7, toml 1.1.6, and rustls
0.23.45, the last of which is why this is a release rather than a wait — plus a
corrected qualification record. Anyone on 0.7.29 gains nothing here but the
updated libraries.

## 0.7.29

- Added `cargo run --example qualify-federation`, which reports every target by
  the Herdr version and protocol it answered on and then measures how long a
  change made outside this client takes to arrive. Recorded against a fleet
  holding both Herdr 0.8.0 (protocol 19) and 0.9.0 (protocol 22): 46 ms and
  7.9 ms respectively, against a five-second refresh interval, which is the
  first evidence that 0.7.27's subscription ordering works where it was aimed.
  Herdr 0.9.0 turns out to report no capability object either, so the feature
  gates are answered by the protocol floor today.

## 0.7.28

- Fixed quick replies and terminal keys not responding to a tap on the phone.
  Both prevented `pointerdown`'s default to keep the soft keyboard from opening
  for a button that needs no typing, and then waited for a `click` that iOS can
  withhold for exactly that reason — so the tap did nothing and the control read
  as broken rather than slow. They now act on `pointerup`, with `click` kept for
  activation that produced no pointer event at all. The page harness taps the
  way a phone does rather than calling the click handler directly, which is why
  this was invisible to it.

## 0.7.27

- Fixed events being dropped at every subscription against Herdr 0.9. Herdr 0.9
  starts a lifecycle subscription at the live edge rather than replaying what it
  retained, and this subscribed after taking the snapshot the subscription was
  meant to keep current — so anything that changed between the two was lost, and
  the target stayed wrong until some later refresh corrected it. The
  subscription is now opened first. A target in backoff is still snapshotted
  first, where that is the cheaper way to learn it is back.
- Support for a target's Herdr is now asked by name instead of by protocol
  number. A feature states what it needs, and it is answered from the
  capabilities a host reports about itself, falling back to the protocol that
  first carried the feature for hosts that report none. A protocol newer than
  the tested one is accepted rather than refused, and `doctor` reports the
  distance; an older one names the features it costs rather than reading as a
  bare warning.

## 0.7.26

- Copying a file from the TUI is no longer capped at 32 MiB. File drop and
  explicit-path upload read the whole file into memory before sending any of
  it, so they inherited the clipboard's ceiling — a bound on this process's
  memory — while the daemon underneath would move up to `transfers.max_bytes`,
  a gibibyte by default. The bytes now stream from disk in bounded chunks,
  hashed as they are sent, and a file is measured against the host's ceiling
  instead. A read that stops part way cancels the transfer rather than
  attesting to a partial file, and the failure settles the batch it belonged
  to. Peak memory is now a window rather than the file, so a copy is bounded by
  what the target's disk will take rather than by what a frontend will hold.
- Fixed the daemon reading a whole transfer back into memory to describe it.
  Every local upload finished by reading the staged file to produce the receipt
  its sender is checked against, and a file offered from this machine was read
  whole to compute its digest. Both were bounded in practice only by the 32 MiB
  ceiling above, so raising that would have moved a gibibyte from a frontend's
  memory into the daemon's: measured over a 1 GiB copy, peak resident memory was
  1069 MB before and 28 MB after. Receipts and digests are now computed in
  blocks.

## 0.7.25

- Fixed the browser cutting off the right of every line on a phone. The page
  subscribed with a fixed eighty columns, and the first subscriber to a pane
  opens the route at the size it asks for — so a phone reshaped panes that were
  fifty-four columns wide to eighty, then could not draw eighty columns legibly
  on a phone-width screen. A third of each line sat off the edge, reachable only
  by panning and indistinguishable from output that was never sent. The size
  asked for now follows the viewport, measured at the same minimum font size the
  page will draw at.
- Fixed `--config <name>` with a bare file name failing every configuration
  write, which meant a device could never pair against it. `Path::parent` of
  such a path is the empty path rather than the current directory, and securing
  the empty path fails; the daemon reported a configuration directory it could
  not secure and named no directory. Adding a target and revoking a device
  failed the same way.

## 0.7.24

- Fixed the browser client stalling on any connection slower than a shared
  network. Every successful read of a target moved a `last_success` timestamp,
  and the daemon decided whether to republish a target by comparing whole
  values — so every read looked like a change, and every change sent the entire
  target, every workspace, pane and agent, to every attached client several
  times a second. Against one session with nine panes and seven agents that was
  two megabytes every twenty seconds to a viewer doing nothing; it is now 342
  kilobytes. Nothing displayed the timestamp that caused it. An update is now
  rare rather than small: each one is still a whole snapshot, and sending a
  difference instead is still to come.
- Added `apt install super-herdr`, served from a signed repository at
  https://mikro-design.github.io/apt, with a one-line installer that adds the
  repository and installs in a single command. The last ten releases stay
  installable, so a version can be pinned or stepped back to. `dpkg -i` is gone
  from the README: it resolves no dependencies and never upgrades.
- An apt install that fails because the system has half-configured packages now
  says so, and names them, rather than passing on an error about whichever
  unrelated package is broken.

## 0.7.23

- Fixed creating a workspace not moving to it. 0.7.22 said it followed Herdr's
  focus and moved nowhere at all. Nothing refreshed a target when an operation
  completed, so at the instant a result landed the federation still described
  the session as it was beforehand. The frontend adopted that focus, selected
  the pane the person was already on, and the refresh carrying the new
  workspace then arrived to find a selection it must not disturb. The frontend
  now waits for a focus the session did not already hold, and the daemon asks
  the target for a snapshot when an applied operation changes what a snapshot
  would say. Creating a tab, splitting a pane and moving a workspace were
  affected the same way.

## 0.7.22

- Fixed the selection jumping to another machine after creating a workspace.
  The operation follows Herdr's focus, but nothing recorded whose focus to
  follow, so the frontend fell back to its startup rule and selected a pane on
  whichever live target held the most agents, workspaces and panes. Creating a
  tab, splitting a pane and moving a workspace jumped the same way. The session
  the operation acted on is now carried with it, and a session that has not
  reported its new focus yet is waited for rather than replaced.
- Rewrote the README opening around the questions the product answers — which
  agent needs you, what you can safely send it, and which machine and session
  receives it — rather than the parts it is assembled from.
- Updated `sha2` to 0.11, `base64` to 0.23.1 and `toml` to 1.1.5.

## 0.7.21

- Fixed file transfers to and from hosts without GNU coreutils. Every transfer
  script hashed with `sha256sum`, which a stock macOS does not have, so
  transfers failed there with an error about a shell script rather than about a
  missing program. The scripts now try `sha256sum`, `shasum -a 256`, then
  `openssl`.
- Added an agent inbox: a daemon-owned projection of agents into needs-you,
  working and recent, keyed by qualified agent identity and re-resolved against
  the live federation before anything is sent. The browser opens on it with the
  full hierarchy one tap away, and agents can be pinned, muted or snoozed.
- Agent identity now prefers the agent session Herdr reports where one is
  present, so an agent that moves pane keeps its card, its place in the queue
  and any pin. The field is optional and absent at protocol 19, so panes remain
  the fallback.
- Browser quick replies are configured rather than inferred. Herdr's documented
  API does not describe what a blocked agent is asking, so semantic response
  buttons remain deliberately unavailable rather than guessed from terminal
  contents. Configure them with `[[quick_replies]]`.
- Added opt-in paired-device attention alerts under the desktop's existing
  filters, coalescing and rate limits, with per-agent needs-you-only, mute and
  snooze modes. Alerts carry bounded metadata only and reach a device while its
  page is running; waking a closed browser needs Web Push and is not built.
- Added file transfer surfaces that the protocol has carried since it was
  written but no client offered: browser fetch from a target with size, source
  and digest shown before any byte moves, a bounded remote file picker over
  configured roots, and desktop save and host-to-host transfer from the same
  right-click menus.
- Added `super-herdr doctor`, a read-only pass over configuration, targets, the
  daemon socket, the browser route, pairing, clipboard, notifications and
  transfer dependencies. It reports corrective commands without running them and
  redacts host names, destinations, paths and URLs so its output can be shared.
- Added `super-herdr plugins`, showing what is installed on every host and what
  differs. Plugins are matched by the source they were installed from rather
  than by the server-local id a host gave them. Produces a pinned lockfile and
  an install plan; it runs nothing.
- Added local names, favourites and numbered jump slots that never rename a
  Herdr resource. A name is suspended rather than applied when the host calls
  the resource something else, because a reused id must not inherit a name.
- Added `super-herdr target import`, which lists the hosts in an OpenSSH
  configuration and adds only the aliases named explicitly, probing each on its
  own first. Targets can carry local tags.
- Documented the four ways a paired device can reach a daemon as peer choices,
  and added a threat model for the proposed remote development preview, which
  remains unimplemented.

## 0.7.20

- Prepared the repository for public contributions with a security policy,
  contribution guide, issue forms, pull-request checklist, and broader ignore
  rules for local credentials and editor state.
- Added a public-preview warning and quick start to the README, moved upgrade
  history into this changelog, and removed personal machine identifiers from
  test fixtures.
- Updated release examples and the roadmap to match the deployed hosted bridge.

## 0.7.19

- Replaced the three-row phone terminal-key grid with visible one-tap replies
  and one scrolling key rail.
- Kept the file picker pinned, returned the reclaimed height to the terminal,
  and opened the first waiting attention batch without another tap.

## 0.7.18

- Added a bounded 32 MiB browser file picker for PDF, DOC/DOCX, PPT/PPTX, and
  arbitrary files.
- Verified the remote byte count and SHA-256 digest, retained ordinary
  filenames safely, and reported the daemon's exact refusal when transfer
  failed.

## 0.7.17

- Kept the exact selected pane through disconnects, reconnects, and pane
  disappearance until the user explicitly navigates elsewhere.
- Rebuilt the phone view around a readable, pannable terminal and one compact
  attention section.

## 0.7.16

- Reported a paired-device name collision before consuming the one-time code,
  allowing the browser to choose another name with the same code.

## 0.7.15

- Selected the Rustls crypto provider before the hosted connector opens TLS.
- Recognized the reserved hosted address when explicitly configured and
  presented the pairing code as eight single-character boxes.

## 0.7.14

This is the minimum browser release recommended for secure pairing.

- Removed the pairing code from the scanned URL and required the user to type
  it into the fixed site.
- Added a fresh six-digit comparison number and required explicit approval in
  the trusted Super-Herdr TUI before creating a device.
- Required a paired device on every browser route, including loopback.

## 0.7.1

This release closed a reverse-proxy authentication problem in 0.7.0. Version
0.7.0 treated every connection arriving from loopback as local. A reverse proxy
that terminated TLS and forwarded to loopback therefore let remote visitors
bypass pairing.

If version 0.7.0 was served through a reverse proxy, assume every device that
could reach that proxy had the same access as a paired device. Those visitors
hold no token that `device remove` can revoke. A daemon reached through an SSH
forward of its Unix socket, or bound to loopback with nothing in front of it,
was not affected.

Version 0.7.2 also fixed atomic paste for targets whose Herdr API socket was
supplied by session discovery rather than written directly in configuration.
