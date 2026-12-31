# Google Maps Android transit time evaluation

Run on December 31, 2026 using a Pixel 9 Android Emulator (`sdk_gphone64_x86_64`, Android 16/API 36), Google Maps `25.11.01.735126028`, signed out. The emulator clock was set to `Asia/Calcutta`, and the fixture was the public transit route from Grand Central to JFK Terminal 4 in New York.

Device actions ran over ADB through `phone-cli` 0.7.5 built for Windows from commit `18bb971fbb454be6bc36ad6996ea517d62bca537`. Each `commands.jsonl` records the exact argument vectors with a placeholder for the emulator serial. Each `wait-ms` entry is a harness pause. A step is one measured `phone` invocation, including screenshots. Latency sums measured subprocess time and pauses. Setup, time between batches, and manual screen review are outside that sum.

The baseline followed ordinary controls without the new guide. The guided runs followed the proposed reference with visual checks between actions. These are single observations on one emulator. The arrival trials start with a `Leave`/`Today` picker. The reset trials use the same applied `Arrive` schedule.

| Task and pass condition | Baseline | Guided |
| --- | --- | --- |
| Open last service and report the first displayed departure weekday and time | Fail, 5 steps, 13.50 s. The picker remained on `Leave`; no last-service chip was applied. [Screenshot](baseline-last/result.png) | Pass, 6 steps, 25.68 s. `Last available time`; the first route departed Friday at 2:35 AM and arrived at 3:39 AM. [Screenshot](guided-last/result.png) |
| Find an itinerary arriving by 7:00 AM New York time on Friday, January 1 | Fail, 14 steps, 35.88 s. The baseline attempted a device-zone conversion to 5:30 PM and the minute edit also failed to stick. The applied chip read 5:56 PM and the first arrival was 5:45 PM. [Screenshot](baseline-arrive/result-expanded.png) | Pass, 12 steps, 24.95 s. The chip showed 7 AM on January 1; the first route departed at 6:06 AM and arrived at 6:51 AM. [Picker](guided-arrive/picker.png) and [result](guided-arrive/result.png) |
| From the applied future arrival deadline, restore current departures | Fail, 3 steps, 8.32 s. Reset filled `Leave` and `Today` in the open dialog; the old route list was still behind it. [Screenshot](baseline-reset/result.png) | Pass, 5 steps, 16.72 s. `Set` applied the draft. The `Leave 4:00 PM` chip returned and a public transit row showed a live departure. [Screenshot](guided-reset/result.png) |

In a separate exploratory run, entering exactly 5:30 PM produced a New York arrival of 5:25 PM. That helps distinguish the timezone interpretation from the minute-entry problem in the baseline. The explicit 7:00 AM test above verifies the target time against both the applied chip and the actual transit row.

The Windows npm wrapper blocker is already tracked in [phone-cli issue #52](https://github.com/lusor-ai/phone-cli/issues/52). Exploratory tree reads also hit a startup Android system dialog, intermittent dump failures and a stale reference after the live results changed. The timed runs reused the same native CLI in screenshot mode. Screenshots show public route data from the signed-out emulator.
