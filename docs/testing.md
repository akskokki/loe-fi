# Testing

Three levels: unit tests and the convergence harness run on one machine (and in CI), the manual
checklist below needs two or more machines on one network.

## Unit tests

```bash
npm test
```

Tests sit next to the code they cover (`src/**/*.test.ts`) and use Node's built-in test runner.

## Convergence harness

```bash
npm run harness                                                    # 5 peers, 10 s of edits, 30% packet loss
npm run harness -- --peers 8 --seconds 20 --drop 0.5 --outage 6 --kill-reference
```

Starts several peers on this machine and lets them make conflicting random edits over the real
network code. Then it waits until every peer:

- has the same state fingerprint,
- sees all the others alive,
- follows the highest node as time reference, with a session clock within 10 ms of the others,
- holds every sample file a track uses.

It prints a table and exits with 0, or prints FAILED and exits with 1 if that hasn't happened 30 s
after the edits stop. Every peer's log goes to `logs/harness-<time>.log`.

| Option | Default | What |
|---|---|---|
| `--peers N` | 5 | Peers; each joins a random earlier one |
| `--seconds S` | 10 | How long the peers keep editing |
| `--rate R` | 4 | Edits per second per peer |
| `--drop P` | 0.3 | Share of received packets each peer throws away |
| `--outage S` | 0 | Take one random peer offline for S seconds mid-run |
| `--skew MS` | 500 | Shift each peer's clock by up to ±MS, to exercise clock sync |
| `--samples N` | 3 | Generated WAV files that random peers add; the others must fetch them |
| `--kill-reference` | off | After converging, stop the time reference and check that a new one takes over without session time jumping |
| `--seed N` | 1 | Repeats the same edits and join order (packet loss stays random) |
| `--port P` | 17100 | First port; peers use P, P+1, … |
| `--verbose` | off | Also print every peer's log |

## Manual test between machines

Run `npm run peer` on one machine and `npm run peer -- --join <its address>:7051` on the others
(setup in the README). The headless peer prints its log to the terminal and takes these commands:

| Command | What it does |
|---|---|
| `add kick`, `add ~/sounds/my_cowbell.wav` | Add a track with a preset (kick, snare, hat, clap, tom) or a sample file |
| `t kick 1 5`, `t kick 1-4` | Toggle steps, counted from 1 |
| `mute kick`, `unmute kick`, `del kick` | Change a track's status |
| `play`, `stop`, `bpm 90`, `steps 8` | Playback and settings |
| `show` | The grid, the members, the state fingerprint and the clock |
| `offline 10` | Drop all packets for 10 seconds |

1. **Changes spread.** `add kick` and `t kick 1` on one machine. The others log `<- track kick added`
   and `<- kick step 1 on (by …)` almost at once, and `show` prints the same fingerprint everywhere.
2. **A third member.** Join a third machine to any of the first two. It gets the whole grid at once
   and `show` lists every member.
3. **Concurrent edits.** Toggle the same step on two machines at the same moment. After a second,
   `show` prints the same grid and fingerprint everywhere.
4. **Failure.** Quit one peer (`quit` or Ctrl+C). The others log `- member … timed out` after about
   5 seconds and keep syncing.
5. **Network split.** `offline 10` on one peer, and make changes on both sides meanwhile. When it
   comes back, the members are logged as `back` within about 5 seconds and every peer has both
   sides' changes. Turning Wi-Fi off works too.
6. **Playhead.** After `play`, `show` prints the same step and names the same time reference on every
   machine. Quit the reference: after about 5 seconds the others elect a new one and stay in step.
   With `npm run ui` on two machines you can hear it.
7. **Sample files.** `add <an audio file>` on one machine. The others log `<- fetching sample …` and
   `<- got sample …`, and `show` counts it under `sample files held` (needs 7051/tcp open).
