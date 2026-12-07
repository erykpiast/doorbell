# Radio noise and false chimes

## Problem

The chime played with nobody at the door, about once every 2 hours. A real press played the chime and then the melody. The melody plays for the second press of a series.

## Cause

1. **Noise decoded as a press.** The 433 MHz receiver module outputs about 2,800 noise edges per second when the sender is silent. `decode()` accepted any 24-bit pattern, so noise became a press. The most common noise code is `0x000000`. Noise never produced the real code `0xA55A5A` in the logs.
2. **A real press split into two presses.** A late frame often arrives more than `RELEASED_AFTER` (0.5 s) after the last one. The receiver published a release and then a new press. The chime client counted the new press as press #2 and played `melody.wav`.

## A noise source with a 57 s period

All 8 false events from 6 Dec 17:30 to 7 Dec 09:22 fall on a grid of exactly 57.0 s (maximum deviation 2 s, timestamps have 1 s resolution). The source is not identified. It transmits all the time, and only some of its bursts decode as a frame. The log also shows repeated frames of other codes: `0x02D9C8`, the `0x42B5xx` family, and runs of `0x000000`.

## Fix

- `listen.py` accepts only `EXPECTED_CODE` (`0xA55A5A`). It logs every other decoded code as `rejected`. One exact frame is enough for a press. A rule that needs 2 frames would miss about a third of real presses, because the decoder loses or corrupts many frames.
- `chime.py` treats a press less than `DOORBELL_DEBOUNCE` (2 s) after a release as a continuation of the last press. It plays no new sound.
- `listen.py` rotates `~/doorbell.log` at 2 MB and keeps 5 old files. It writes the `edges=` heartbeat and `~/frame.log` once per minute.

## Check

```bash
journalctl -u doorbell.service -u doorbell-chime.service -o cat -f
grep -a rejected ~/doorbell.log
```

- A real press shows one `press`. A late frame shows `chime: press continues the last one, no new sound`.
- A `rejected code=0x000000` line is noise that the filter removed. If it falls on the 57 s grid, it is the periodic source.
- If a real ring plays no sound, search `rejected` lines near that time. A real ring that decodes only as corrupted frames is the known risk of the exact-code filter.

## Result

After the fix, a 4-hour test (11:25 to 15:20) produced no false chime and rejected 12 noise frames. Real presses played one chime and no melody.
