# Split presence v2: design

Status: design, verified on hardware (trackball Mule), 2026-11-28. Not implemented.
Base: `svalboard` 3ffa0b3c57. Combines with the DMA receive prototype
(`investigate/lowclk-link`, 61052a98ff).

## Summary

- The 25-byte presence ping (`presence_rpc_t` on `KEYBOARD_SYNC_A`) goes away.
- The updater learns the other half's update state from its own protocol:
  `KEYBOARD_UPDATE` INFO. Every updater release in the field (x4.1 to x4.6.8)
  answers it the same way.
- Three new messages replace the ping: a short PING (8 bytes, retried), a
  SETTINGS sync (sent when it changes, retried until acknowledged) and an
  IDENT request (pointer, board and side, asked once per pairing).
- They are **new op bytes on the existing `KEYBOARD_SYNC_B` RPC**, not new
  transaction IDs. A new transaction ID would stop old and new halves from
  talking at all (below).
- A half that answers INFO but not PING runs older firmware. The half with USB
  keeps typing working, pushes no settings, and reports "update the other half".
  The relay still installs it (tested down to x4.1).

## Hardware findings

Trackball Mule: right half with USB (`sval:E465B0621725122B`), left half
(`sval:E464B4B293221323`). Test-only builds (never for a PR) in
`Svalboard/handoff/split-presence-v2/`:

- `old-x468-lt.uf2`: x4.6.8 plus `SVAL_LINK_TEST` (reads the left half's link light state).
- `oldest-x41.uf2`: x4.1, the first release with the in-firmware updater.
- `b-noping.uf2`: 3ffa0b3c57 with a dev hook: ping mode 0 (normal), 1 (no ping)
  or 2 (no ping, presence from INFO), set at runtime by link-test op 4.
  Boots in mode 2.
- `b-faults.uf2`: as above, plus `SVAL_RELAY_FAULTS` (injected relay faults).
- `b-side.uf2`: as `b-noping`, plus the other half's side taken from INFO.

All are no-chord twins built with `build_twin.sh`. The Mule ends on
`final-3ffa.uf2` (a plain twin of 3ffa0b3c57), presence MATCH.

### F1. New transaction IDs would cut the link

Both halves fold `NUM_TOTAL_TRANSACTIONS` into every handshake
(`platforms/chibios/drivers/serial_protocol.c`), and the table is pinned by
`tools/split_table_golden.json` (P1). A new ID on one half makes every
transaction fail against the other: no keys, no relay. So the new messages
live inside existing RPCs.

`KEYBOARD_SYNC_A` can't carry them either. An old half reads any `SYNC_A`
request as `presence_rpc_t` with no length check on its first 18 bytes, so a
short new frame would overwrite its scan timing with stale buffer bytes.

`KEYBOARD_SYNC_B` dispatches on its first byte. On every release from x4.1 to
now, an unknown op at 0x80 or above falls through to `scanlab_handle`, which
does nothing and answers all zeros. Ops in use: 0xA5, 0xA7, 0xA8, 0xA9, 0xAE,
0xB1, 0xB7, 0xB9. 0xC0 to 0xC3 are free in every release.

### F2. An older half when the ping stops

Measured with an x4.6.8 left half and the `b-noping` master:

| Case | Link light on the old half | Restart? | Link |
|---|---|---|---|
| The old master restarted on purpose (its STOPPING ping went out), the new master never pings | Off: the half disarmed and never re-arms | No | Up |
| Paired, then the ping stops with no STOPPING (a hard reset, a crash, the BOOTSEL button) | **On (amber) after 1.5 s, and stays on.** Seen for 30 s and through a master reboot. Clears on a power cycle or an update. | No (`losses` stayed 1) | Up |
| x4.1 to x4.4 | None: these have no link light (added in x4.5) | No | Up |

- The split watchdog never fired. QMK's watchdog only acts before the first
  good transaction after boot.
- "Link up": the link-test RPC, INFO and full relays all crossed the link the
  whole time. Nobody pressed keys (no input to the host PC).
- The old half keeps the settings the last old ping gave it, in RAM. After a
  restart it uses its own saved settings (`read_eeprom_kb`; only the ping
  overwrites them).
- **Customer impact, either-hand builds (every release file):** a master without
  the ping drops the other half's keys and pointing. `sval_side_other_set()` is
  only fed by the ping reply, and `sval_side_row_allowed()` takes the other
  half's rows only once it reported its side. Measured: Sval 0x33 reported the
  other half not connected and "keys and pointing dropped". With the side taken
  from INFO `hand` (`b-side.uf2`), the same x4.6.8 half read connected, side
  left, keys not dropped. So the new master **must** feed the side from INFO for
  old halves. INFO `hand` is the running side (`sval_side()`) since x4.1.
- The old half's after-update window waits for the ping's update light. With no
  ping it turns red 60 s after its own commit (measured). This only happens when
  a new master installs an *older* image on the other half; a new image makes it
  a new half.
- Right after a relay commit the tool once read presence INVALID, then VERSION a
  moment later. With presence from INFO, the first answer after the master's
  boot took up to about 5 s, and one post-install check read "no answer". Ask
  INFO at once after boot and retry fast.

### F3. The relay and the old ping

Code: the ping reply's `update_presence_t` feeds `update_split_presence_result()`.
Everything below reads it:

- `manifest_load(to_other)` and `other_device()`: ARM for the other half needs
  MATCH or VERSION, else UNAVAILABLE.
- The pair UF2 boot relay: `wait_step()` / `update_pair_peer_takes()`.
- `op_settings_reset` for both halves.
- The after-update window (MATCH, `awaiting_match`) and the green flash.
- INFO flags bit 5 and STATUS byte 22, which Keybard and `sval_update.py` read.
- On the half without USB: `updater_split_pinged()` (a pair record that finds
  the cable moved) and the update light come from the ping.

Hardware, `b-noping` master:

| Test | Result |
|---|---|
| Mode 1 (no ping, nothing in its place), relay to the other half | Refused: presence "none" |
| Mode 2 since boot, `pair` with an x4.6.8 left half | Relay done (6.0 s), then this half; MATCH after 5.0 s |
| Mode 2, relay x4.1 to the left, then `pair` onto x4.1 | Both done; MATCH after 4.9 s |
| `b-faults`, relay 1 (two dropouts injected) onto x4.6.8 | Done, 2 resumes |
| `b-faults`, relay 2 (link silent 6 s at 50 %) | Failed UNAVAILABLE at 50 %. The left half kept running x4.6.8, its session timed out to IDLE, the link stayed up |
| Then a pair UF2 copied to BOOTSEL (boot relay, presence from INFO) | Done 11.2 s after boot; MATCH |

So no part of the relay needs the old ping once presence comes from INFO. INFO
carries everything `update_presence_t` did: protocol, hand, pointing, fw
version, git hash, dirty (flags bit 5), and the session state in the reply
header ("updating").

### F4. Field firmware

| Releases | Updater | Ping fields | Link light | Notes |
|---|---|---|---|---|
| v4.0 and older | none | — | no | UF2 by hand only; out of scope, as today |
| x4.1 – x4.4 | protocol 4, INFO 15 B | 18 to 22 B | no | relay slow path; tested x4.1 |
| x4.5 – x4.6.7 | protocol 4 | 25 B | yes (bool quiet) | |
| x4.6.8 | protocol 4, fast path | 25 B | yes | 248 B request buffer (local only; table on the wire unchanged) |

All share the three keyboard RPC IDs, so all talk to a new half.

## Message formats

All new frames ride `KEYBOARD_SYNC_B`. Byte 0 is the op, byte 1 the protocol
version (1), the last byte(s) a CRC. A reply echoes op and version. An old half
answers all zeros, which fails the op byte.

### 0xC0 PING (master to slave, 8 bytes)

```
[0xC0][ver][flags][seq][master_boot][settings_gen u16][crc8]
flags: bit0 SUSPEND  bit1 BUSY  bit2 STOPPING
```

Reply (8 bytes):

```
[0xC0][ver][slave_flags][seq][slave_boot][applied_gen u16][crc8]
slave_flags: bit0 settings applied for this master_boot, bit1 updater active,
             bits 4-7 the highest SETTINGS version it takes
```

`crc8` is `usplit_crc8` over the bytes before it. An old half's all-zero reply
fails the op byte first.

- Every 500 ms while the link is not paused, as today.
- Retry: up to 3 tries per period, spaced over later housekeeping passes (no
  blocking loop). The other half counts as gone after 3 periods in a row with
  no good reply (1.5 s), the same threshold the link light uses.
- `master_boot` and `slave_boot` are random at boot. A change means the other
  half restarted: IDENT and SETTINGS again, and INFO at once.
- Fits the slave's 8-byte RX FIFO even without the DMA fix.

### 0xC1 SETTINGS (master to slave)

```
[0xC1][ver][master_boot][gen u16][len][block ...][crc16]
```

Block version 1 (22 bytes): `scan_prewait_us`, `scan_postwait_us`,
`scan_period_us`, `scan_idle_period_ms`, `scan_idle_after_ms`,
`scan_deep_after_s`, `scan_deep_period_ms` (u16 each), `idle_flags`,
`scan_deep_clock_idx`, debounce mode, pad gestures, `pad_tuning` (u16),
`pad_palm`, `pad_mode`, update light. (`turbo_scan` is gone: it only served
halves older than the wait fields.)

- Sent when `gen` changes, or when a PING reply shows the slave has not applied
  this `master_boot`/`gen`. Retried with backoff (50, 100, 200, then 500 ms)
  until the reply or a PING acknowledges it.
- The slave applies the whole block at once, in RAM only (as today), and only
  for a good CRC and a version it takes. A new field means a new block version;
  the master sends the highest version both sides take.
- About 30 bytes on the wire: it needs the DMA receive fix at a low deep-idle
  clock. The retry covers a lost one.
- Reply: `[0xC1][ver][status][gen u16]`. Status 0 applied, 1 bad CRC or length,
  2 version not taken.

### 0xC2 IDENT (master to slave, 2 bytes)

Reply: `[0xC2][ver][pointer 5][board 5][side][crc8]`, the blocks the old ping
reply carried (`sval_pointer_identity_t`, `sval_board_identity_t`, Sval 0x2C,
0x33, 0x38). Asked at pairing and when `slave_boot` changes.

### Update state (no wire format of its own)

`update_split.c` polls `KEYBOARD_UPDATE` INFO itself and builds the
`update_presence_t` the rest of the updater reads, in RAM. The 17-byte wire
struct and `update_split_presence_fill()` go away.

- When: at once after boot and after every pairing; when `slave_boot` changes;
  every 2 s while idle; every 500 ms while the after-update window, a pair boot
  wait or a host session needs it. Skipped while a relay runs (it reads INFO
  itself; `update_split_other_info` already answers BUSY).
- `master_seq` starts from a random value at boot, so a slave's retry cache
  never answers a fresh master's first INFO with an old reply.
- For an old other half the same INFO feeds `sval_side_other_set()` from `hand`
  (F2), so its keys count.
- The slave's `updater_split_pinged()` becomes "a PING or a KEYBOARD_UPDATE
  request since boot".

## Mixed firmware

| Pairing | Keys | Settings | Link light | Update / Keybard |
|---|---|---|---|---|
| New master, new slave | Work | SETTINGS, acknowledged | PING drives both halves | INFO presence; MATCH or VERSION |
| New master, old slave (x4.1 – x4.6.8) | Work: side from INFO | Not pushed: the old half keeps the last values it had, or its saved ones after a restart | Old half: off if it disarmed or restarted; **stuck amber** if the old master stopped without STOPPING while it stayed powered (until a power cycle or the update) | VERSION: "update the other half". Relay and pair install work (tested x4.6.8, x4.1). Pointer and board identity of that half: not reported |
| Old master, new slave | **Dropped** on either-hand builds unless the new half answers `SYNC_A` (open question 1): the old master takes the side only from the ping reply | Not taken: the new half uses its saved settings | New half: never armed (no PING), off | Old master sees presence INVALID unless the new half answers `SYNC_A`; Keybard can still update the half with USB |
| During a relay | Paused (as today) | Deferred | Suppressed while the updater is active | Relay reads INFO itself |
| After a failed relay | Work | Unchanged | As before the relay | The other half keeps its old firmware (tested); its session times out to IDLE; a retry or a pair UF2 boot relay finishes it (tested) |
| Pair UF2 on the half with USB, old other half | Work | — | — | Boot relay waits for INFO presence; tested done in 11.2 s |
| Pair install: relay done, own install failed | New slave, old master: row 3 | | | Keybard installs the half with USB again |

## With the DMA receive fix

- The DMA fix is needed anyway: QMK's own master-to-slave buffers (the 16-byte
  RGB sync, the relay's PAGE2) overrun the 8-byte FIFO at a low clock too.
- PING (8 B) and the INFO request (4 B) fit the FIFO, so link health does not
  depend on DMA. SETTINGS (about 30 B) relies on DMA at a low clock, with the
  retry as backup.
- Ship both in one release: DMA receive on the half without USB, then presence
  v2 on top. A new slave with the DMA fix also takes an old master's 25-byte
  ping reliably at a low clock (if it still answers it, open question 1).
- An old slave paired with a new master no longer gets the long ping, which
  removes the failure that started this work for that pairing; its RGB sync can
  still drop bytes at a low clock (as today).

## Test plan

Host tests (`tests/sval_updater`, `tests/sval_link`):

- PING, SETTINGS, IDENT encode and parse; a zero reply reads as an old half.
- `gen` and boot-ID logic: slave restart, master restart, lost acks, retries.
- INFO to `update_presence_t`: MATCH, VERSION, SAME_HAND, NONE; side from `hand`.
- `check_split_tables.py --golden`: the table does not change.

Hardware (Mule, no-chord twins):

1. New/new: settings change reaches the other half (each field), ack within one
   period; slave restart and master restart resync; USB suspend (quiet); a
   settings consolidation (BUSY); STOPPING.
2. Low clock: deep idle at 12 and 24 MHz, settings changes and PING loss counts,
   with and without the DMA fix.
3. New master with x4.6.8 and x4.1 slaves: Sval 0x33 keys not dropped, link
   light states, `pair`, pair UF2 boot relay, a failed relay (`SVAL_RELAY_FAULTS`).
4. x4.6.8 master with a new slave: Keybard's pair flow, both answers to open
   question 1.
5. The cable moved to the other half (roles swap) in each mixed pairing.
6. Keybard: what it shows for "other half on older firmware".

## Open questions

1. **Old master, new slave.** Should a new slave still answer an old master's
   `SYNC_A` ping, reply only, frozen (magic, pointer, update presence, board),
   and ignore its settings? Then an old master keeps seeing the side (keys work
   on either-hand builds), can relay to it and can run an older pair UF2 (going
   back a release). Without it, the old master drops the new half's keys and
   pointing until the half with USB is updated. Recommendation: keep the
   reply-only responder for the next releases, then remove it. The new master
   never sends the old ping.
2. Update light: in SETTINGS (as directed) or one byte in PING? SETTINGS works;
   it adds a few acks during an update.
3. The stuck amber light on an old half after a master stopped without
   STOPPING: accept it (typing works; an update clears it), or have Keybard tell
   the user to replug?
4. Keybard: the text for "other half runs older firmware", and whether its pair
   flow installs only the half with USB when the other half already has the
   target version.
5. An old other half's pointer and board identity are not reported (Sval 0x2C,
   0x38 show "not reported"). Acceptable until it is updated?
6. INFO poll cadence (2 s idle): fine for the main loop (one 4-byte request, a
   23-byte reply), or slower?
