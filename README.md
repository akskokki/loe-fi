# Lö-Fi

A real-time multiplayer drum sequencer for the terminal: peers on a local network share one grid, play
it in sync, and share sample files. Design: [docs/design-plan.tex](docs/design-plan.tex); where the code
departs from it: [docs/plan-differences.md](docs/plan-differences.md).

## Setup

1. Node 22 or newer (`.nvmrc`), then `npm install`.
2. Open port 7051 for UDP (sequencer messages) and TCP (sample files) on every machine that runs a peer:
   ```bash
   sudo ufw allow 7051/udp && sudo ufw allow 7051/tcp           # Ubuntu
   sudo firewall-cmd --add-port=7051/udp --add-port=7051/tcp    # Fedora
   ```
   On macOS, allow `node` incoming connections and your terminal Local Network access when asked
   (System Settings → Privacy & Security → Local Network).
3. Audio on Linux needs JACK: on PipeWire, `sudo apt install pipewire-jack`. If audio still fails with
   `libjack.so.0`, start through `pw-jack npm run ui`. macOS needs nothing. Without audio the UI still
   runs and shows `Audio: off (…)`.

## Running

```bash
npm run ui                                  # terminal UI; starts a session
npm run ui -- --join 192.168.1.10:7051      # join any member of a session
npm run peer -- --join 192.168.1.10:7051    # headless peer with typed commands (type help)
```

The first peer prints the addresses others can join with. The UI shows its keys at the bottom of the
screen and needs about 75 columns and 25 rows.

| Option | Default | What |
|---|---|---|
| `--port P` | 7051 | UDP and TCP port |
| `--join HOST:PORT` | | Address of any member of the session to join |
| `--name NAME` | OS user name | Shown to the others (1–16 printable characters) |
| `--samples DIR` | `samples` | Folder for sample files |
| `--verbose` | off | Log every message sent and received |
| `--drop P` | 0 | Throw away this share of received packets, to simulate a lossy network |
| `--no-audio` (UI) / `--audio` (peer) | | The UI plays sound by default, the headless peer doesn't |

Several peers on one machine need their own `--port` and `--samples`, e.g.
`npm run peer -- --port 7052 --samples samples-2 --join 127.0.0.1:7051`. Logs go to `logs/`.

## Development

| Command | What |
|---|---|
| `npm test` | Unit tests |
| `npm run check` | Type check |
| `npm run lint` | Lint and formatting check (Biome, `biome.json`) |
| `npm run format` | Format all source files |
| `npm run harness` | Convergence test with several peers on this machine |

CI (`.github/workflows/ci.yml`) runs the lint, the type check, the tests and a short harness run on every
push. Testing in more depth, including a checklist for testing between machines: [docs/testing.md](docs/testing.md).

Conventions:

- Run `npm run lint` and `npm test` before pushing.
- Tests go in their own commit, and every commit ends with `Co-authored-by` lines for the rest of the
  team ([CLAUDE.md](CLAUDE.md)).
- When the code departs from the design plan, add an entry to `docs/plan-differences.md` in the same commit.

## Code map

`src/` is grouped by the sections of the design plan; tests sit next to the code they cover.

| Folder | Design plan section | What |
|---|---|---|
| `src/state/` | Global state and consistency | The state, with a version stamp on every value; `merge()`; the edit functions; checks for state from the network |
| `src/net/` | Architecture, joining, fault tolerance | `PeerNode`; membership and liveness; the UDP message types |
| `src/sync/` | Playhead synchronization | Bully election of the time reference; session time synced to it |
| `src/samples/` | File sharing | Track keys, the sample store, TCP transfer and fetching |
| `src/audio/` | | Preset sounds, step scheduling, the audio engine |
| `src/app/` | | The programs: `ui/` and `peer.ts`, sharing `cli.ts` |
| `src/tools/` | | The convergence harness |

Where to start: `src/state/state.ts` defines the shared state and how copies merge. `src/net/node.ts`
(`PeerNode`) ties the rest together: it sends and receives messages and drives membership, the election,
clock sync and sample fetching. Both programs are thin front ends on a `PeerNode`.

## Troubleshooting

- **A peer can't join** (it keeps logging `-> JOIN to …`): send the first peer a test packet from the
  joining machine, `echo hi | nc -u -w1 <its address> 7051`. If it logs `ignored a non-JSON packet`, the
  way in works and the joining machine's firewall blocks the replies. If it logs nothing, the packet is
  blocked on the way in.
- **Firewalls:** both directions need the port open, on every machine.
- **Networks:** eduroam and many guest Wi-Fi networks block traffic between devices; use a hotspot or a
  home router. A VM on NAT networking can't be reached: use bridged networking.
- **Sample files never arrive:** 7051/tcp is closed somewhere.
- **Peers on one machine mixed with peers elsewhere** don't work well: the local ones know each other as
  `127.0.0.1`. Use one peer per machine when testing across machines.
