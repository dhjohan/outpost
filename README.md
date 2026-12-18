# Outpost

**Local-first, offline-capable collaborative workspace powered by a custom CRDT sync engine.**

Outpost is built for field inspectors, underground and rural technicians, and disaster-response coordinators — people who work in dead zones with spotty or nonexistent internet. Traditional cloud apps freeze offline or silently overwrite teammates' edits on reconnect. Outpost never blocks on the network: every edit is applied locally, persisted locally, and deterministically merged with everyone else's changes — even across long periods of disconnection.

## Highlights

- **Local-first architecture** — the client is the source of truth; the network is an optimization, not a dependency.
- **Custom delta-state CRDTs** — LWW-Element-Set / RGA-style structures with delta-based propagation for minimal bandwidth.
- **SQLite-WASM / IndexedDB persistence** — durable local storage fully in the browser.
- **Go WebSocket sync relay** — a lightweight relay server for peer synchronization; no centralized locking, no coordination bottleneck.
- **Network Chaos Simulator** — a built-in toggle in the UI: open two tabs, take one offline, make conflicting edits in both, reconnect, and watch deterministic convergence happen in real time.
- **Deterministic convergence** — concurrent disconnected clients merge to identical state, every time, with no central authority.

## Stack

| Layer      | Technology                                        |
|------------|---------------------------------------------------|
| Frontend   | TypeScript, React                                 |
| Storage    | SQLite-WASM / IndexedDB                           |
| Sync       | Delta-state CRDTs, WebSockets                     |
| Relay      | Go                                                |

## Status

Early development. See the roadmap below.

## Roadmap

- [ ] Core CRDT primitives (LWW-Element-Set, RGA) with delta-state propagation
- [ ] Local persistence layer (SQLite-WASM + IndexedDB fallback)
- [ ] React workspace UI with offline indicators
- [ ] Go WebSocket sync relay server
- [ ] Network Chaos Simulator (offline toggle + deterministic merge demo)
- [ ] Conflict-resolution visualization

## License

MIT — see [LICENSE](LICENSE).
