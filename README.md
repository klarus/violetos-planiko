# Planiko for VioletOS

Plan the day, then follow it. A native Rust app in Violet's own look. It works offline and asks for nothing: no network, no account, no permissions (`caps:` is empty).

<img src="evidence/day.png" width="240"> <img src="evidence/running.png" width="240"> <img src="evidence/event.png" width="240">

## What it does

- **Check in and out.** Start when you start and end when you end; the plan keeps the real times.
- **Postpone** moves an event to the next free room. It never lands on something else.
- **Pause** keeps the time spent and puts what is left in the next free room.
- **Plan again** puts the day back in order from now: the most important first, round your appointments, with what was left behind on earlier days. What does not fit goes on to the next day.
- The free room between events is shown, and tapping it plans something there.
- Every change can be undone.

## What it does not do yet

It keeps its own plan: it does not sync with Google Calendar or with Planiko for Android and iOS. It does not remind you, as VioletOS has no scheduled notifications yet.

## Install

Search for Planiko in the Violet Store. Or, from source, copy `Cargo.toml`, `app.txt`, `manifest.txt` and `src/` into `apps/planiko/` of a Violet Agent workspace and run `./build planiko`.

## How it was checked

- Host tests with the Violet SDK cover the rules, the saved form and every page through the same path a finger takes. `VIOLET_PREVIEW=FOLDER cargo test` writes the pages as pictures.
- Built into the AArch64 QEMU image of VioletOS (`9dd1298`), opened from Home and used by touch; what was entered was still there after a restart ([picture](evidence/emulator.png)).
- Not checked on a handset.

If a saved file cannot be read, the app says so and never writes over it.

## License

[MIT](LICENSE). The release binary contains the VioletOS SDK (MIT), its fonts (Inter and Geist Mono, SIL OFL 1.1) and Rust crates under their own licences.
