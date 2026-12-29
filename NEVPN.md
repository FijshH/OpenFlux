# NE.VPN's OpenFlux

This is the OpenFlux that NE.VPN builds its exits and its apps' client from.
It exists so a fix can reach our users the day it is ready, without waiting
for an upstream release.

The code is upstream's, kept so a merge from upstream stays cheap. What we
add is small, separate, and listed below.

## Upstreams

| Remote | Repository | What it is |
|---|---|---|
| `team` | [OpenFluxTeam/OpenFlux](https://github.com/OpenFluxTeam/OpenFlux) | Where development continues since mid-October 2026 (the author, p1neappleXpress, commits there too). `main` is released (`v*` tags); `nightly` runs ahead of it. **Our base.** |
| `p1` | [p1neappleXpress/OpenFlux](https://github.com/p1neappleXpress/OpenFlux) | The original repository. Its `main` stopped at 2026-10-13; everything on it is in `team`. Watched in case it moves again. |

This repository is a GitHub fork of `p1`, so pull requests to either
upstream can be opened from here.

## Branches and tags

- `nevpn` (default): what we ship. An upstream release tag, plus the commits
  listed in [Our changes](#our-changes).
- `main`: upstream's `main`, untouched.
- Tags `vX.Y.Z-nevpn.N`: `X.Y.Z` is the upstream release the branch stands
  on, `N` counts our releases on it. Never move or delete a tag: the Go
  checksum database has already recorded it.

## How NE.VPN uses it

The module path stays `github.com/p1neappleXpress/OpenFlux`, so no import
changes. Every module of NE.VPN that builds OpenFlux replaces it with a tag
of this repository:

```
replace github.com/p1neappleXpress/OpenFlux => github.com/FijshH/OpenFlux v0.18.0-nevpn.1
```

The five modules (`packages/openflux-carrier`, `services/openflux-pool`,
`packages/singbox-core`, `packages/mobile-core`, `packages/desktop-core`)
move together, and the pools and the apps are released together when the
wire changes. That is the NE.VPN repository's invariant 10.

What NE.VPN builds from here: the session and its encryption, the `direct`
and `cupsonline` carriers (and `avito` when enabled), the stripe under the
room carriers, the manager, the tunnel and its L4 exit, `share` links. Not
built: the other services' transports, scripts, phpbox, the CLI, the node
installer, upstream's apps.

## Taking upstream changes

The NE.VPN repository has a Claude Code skill for all of this,
`.claude/skills/openflux` there: from an upstream commit to the pools and
the apps running it.

Single commits (a fix on OpenFluxTeam's `main` or `nightly`, an open PR):

1. `nevpn/upstream-review.sh` lists every upstream commit that is neither
   in `nevpn` nor decided in [`nevpn/ledger.tsv`](nevpn/ledger.tsv). The
   `upstream-watch` workflow runs it daily and keeps one issue up to date.
2. For each commit: take it with `git cherry-pick -x` (the trailer records
   it) and add it to the table below, or add a line to the ledger with
   `skip` or `later` and why. A PR: `git fetch team pull/N/head:pr/team-N`,
   then the same.
3. `nevpn/test.sh`, push `nevpn`, wait for `nevpn-ci`, then `nevpn/tag.sh`.

A new upstream release (`vX.Y.Z` on OpenFluxTeam):

1. `nevpn/rebase.sh vX.Y.Z` makes branch `nevpn-vX.Y.Z` at the release and
   replays our commits; those the release already has are skipped and
   listed. Resolve any conflict and `git cherry-pick --continue`.
2. Remove from the table below what upstream now has; `nevpn/test.sh`;
   `nevpn/upstream-review.sh` (the ledger lines about commits now in the
   release can go).
3. `git push --force-with-lease origin nevpn-vX.Y.Z:nevpn`: `nevpn` is a
   stack of our commits on the release, so it is rewritten here and only
   here. Earlier releases stay reachable through their tags.
4. Wait for `nevpn-ci`, then `nevpn/tag.sh` (`vX.Y.Z-nevpn.1`).

Before tagging, look for wire changes: the handshake, encryption and KDF,
framing, the stripe, a carrier's messages. The pools and the apps move to a
tag together.

End to end, two builds against each other over `direct` and over striped
rooms on [`nevpn/e2e/fakecups`](nevpn/e2e/fakecups/main.go), and an exit
left idle before a device comes back: `scripts/openflux_e2e.sh` in the
NE.VPN repository.

## Our changes

Every commit on `nevpn` that is not on the upstream tag it stands on.

| Commit | Source | Why |
|---|---|---|
| nevpn: this file, the ledger, CI and the upstream watch | ours | Keeping the fork. |
| stripe: release a stopped stripe | [p1neappleXpress#196](https://github.com/p1neappleXpress/OpenFlux/pull/196) | Every stopped stripe kept its delivery goroutine and rings (about 5 MiB): the pool and the phone leaked one per reconnect. |
| session: the client's first ping is repeated until the exit answers it | ours, on top of OpenFluxTeam#4 | #4's one ping raced the client's echo hello and the exit dropped it; it also went out on the carrier the hello came on, waking a lower-ranked one. To offer upstream. |
| transport tests: count a carrier's packets once the handshake has settled | ours, on top of OpenFluxTeam#4 | Two priority tests flaked (1 run in 10 under `-race`) on the hellos #4 adds. To offer upstream. |
| session: an exit stops pinging a client gone for 3 minutes | ours | Exits pinged a gone device forever; on cups.online that is messages from the host's one address, which cups.online then refused (429) for every room. To offer upstream. |
| cupsonline: a refusal (429) quiets every room of the process for a while | ours | Rooms kept sending into the refusal at full pace and the address stayed refused; quiet, it recovers in about 15 minutes. To offer upstream. |
| cupsonline: do not send compact-cursor probes on idle rooms | ours | Upstream 0.18.0's `pullLoop` sent `cursorProbeOffer` once a second on every idle room without a peer; across a node's pool (20+ rooms) that exhausted cups.online's per-IP quota (429) even with zero active users. Probing only when outbound data is queued drops idle cursor RPCs to zero. |
| cupsonline: wait past 429 cooldown (20m) and probe single-flight on recovery | ours | `refusalPauseMax` of 10m sat below cups.online's ~15m cooldown and all rooms woke simultaneously, keeping a refused host in a permanent 10m 429 loop. Cap at 20m and admit one recovery probe until accepted. |
| cupsonline: an exit can join its rooms as their owner (`SetOwner`, `CreateRoomAs`) | ours | From an address cups.online has flagged, every room page answers 403 to anyone but the room's creator, while the creator still opens it. NE.VPN's lt-1 lost every LTE session that way on 2026-11-03. An exit that keeps the session its rooms were made in works on; joins also stop adding a new anonymous user per reconnect. |
| transport, tunnel: `WindowHinter` TCP buffer sizing | [OpenFluxTeam `fc482b7`](https://github.com/OpenFluxTeam/OpenFlux/commit/fc482b7ddcc2c9aea1ddd488d253b93c526f0341) | Prevents TCP buffers from overflowing slow relays into CoDel drops. |
| stripe: Reed-Solomon parity, `NoFEC`, urgent frames | [OpenFluxTeam `db1c48e`](https://github.com/OpenFluxTeam/OpenFlux/commit/db1c48e55d16374d701f3e131cb1cda42e57718d) | Adds `NoFEC` for cups/avito and avoids spare copies on losing lanes. |
| cups: cursor limits (`<=128` cursors, `<=65535`), `rpcBudget`, text channel (`CUPS_CODE=1`) | [OpenFluxTeam `3e526f7`](https://github.com/OpenFluxTeam/OpenFlux/commit/3e526f7419d25821e4debe32429d15dedd8dd14a) | Live `cups.online` deletes rooms (`404`) when a cursor call exceeds 128 cursors or coordinate 65535. Also adds per-node RPC rate budgeting and the `shared_editor_change_code` text channel (`{"v":3}` rooms). Kept `refusal.go` 20m single-flight 429 cooldown on top (including `codeLoop`). |
| cupsonline: `SetNoCreate` on exit | ours | Lets a pool run `cups.online` in the exit role (required by `{"v":3}` text rooms so exit writes even rooms and client writes odd) without auto-creating untracked rooms when all listed rooms are gone. |
| cupsonline: adaptive text-channel write size (AIMD) | ours | Halves `codeLoop`'s max blob size (`23 KB` down to `3 KB`, ~`8.2 KB` patch JSON) on non-429 write errors/timeouts or slow replies (`>=1 s`) and grows it back on consecutive fast near-limit writes (`<400 ms`), stopping the 5 s RPC timeout spiral on lossy peering paths. Drops oversized held pieces in `takeCodeBlob` when the limit shrinks so writers never deadlock. |

The `upstream-watch` issue and `nevpn/ledger.tsv` hold everything not taken.
