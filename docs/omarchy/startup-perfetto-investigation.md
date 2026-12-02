# Startup regression: scheduler evidence and optimization queue

Measured 2026-12-02 on the same tablet and retained disposable guests used for
the [whole-stack comparison](mainline-startup-comparison.md). The earlier
untraced comparison measured 13.720 s versus 20.681 s median handover. The
scheduler traces below locate most of the additional work in main-shell startup;
they do not identify a particular C++ function as its cause.

## Controlled capture

The order was older/RC2/RC2/older, one trace per block, with a discarded warmup
after each APK change. Both stacks used mobile UI, 2800×1752, scale 2, warm
filesystem caches, and process-cold launches. Every launch reached the actual
ready marker; none migrated a guest or used timeout handover. Android thermal
status was 0 before and after every capture. No Android reboot was involved.
APK hashes and source revisions are in the whole-stack comparison above. This
measures those artifacts, not a new APK built from the subsequent PR feedback
changes.

Perfetto recorded scheduler switches/wakeups, process creation/exit, CPU
frequency/idle, process metadata and Android logs for 35 seconds, starting two
seconds before launch. The 256 MiB ring buffer retained the complete window in
all four accepted captures. The SQL checks data-loss counters **and** overwritten
and discarded buffers: Perfetto reports some overwrites at informational severity.
Earlier 64 MiB captures lost the beginning of RC2 startup and were excluded.
A separate native sampling attempt produced no usable callstacks and did not
reach real desktop readiness; it was excluded too.

The window begins at the launcher's elapsed-time origin and ends at its first
real ready-marker log. Process birth timestamps divide that window at Cage,
Hyprland and the main Quickshell process. These are chronological intervals,
not a complete dependency graph. Scheduler CPU time is clipped to each interval
and includes only the app UID. CPU sums across cores can exceed elapsed time.

| Interval | Older mean wall (s) | RC2 mean wall (s) | Difference (s) |
|---|---:|---:|---:|
| Host and guest preparation | 1.962 | 2.296 | +0.334 |
| Cage start to Hyprland start | 0.344 | 0.433 | +0.088 |
| Hyprland start to main shell start | 0.825 | 1.668 | +0.843 |
| Main shell start to ready | 9.611 | 17.169 | +7.558 |
| Total | 12.743 | 21.567 | +8.824 |

The four traced totals were 13.228, 21.053, 22.080 and 12.258 s. These two
samples per stack locate work; the earlier six untraced samples per stack remain
the handover benchmark. Instrumentation and run-to-run variation prevent treating
these two sets of totals as interchangeable.

Within main-shell startup, total app CPU increased from 15.746 to 28.294 CPU-s,
and PRoot alone increased from 6.447 to 12.911 CPU-s. The main Quickshell thread
had a mean 63,002 traced-stop intervals on the older stack and 149,950 on RC2
(2.38×). State `t` is a tracing stop, not disk I/O; interval counts are a proxy
for tracing activity, not an exact syscall count. The main thread spent only
about 30–35 ms in state `D` in these captures. More work through PRoot is a
stronger lead than a claim that startup is mostly blocked on disk.

RC2 also starts a separate animated cover and scans the system icon tree three
times before readiness. The cover used 0.362–0.382 CPU-s and the three system
icon `find` processes used 0.453–0.485 CPU-s per capture, excluding their share
of PRoot and shell work. Neither observation alone proves a wall-time saving.

## Optimization queue

Each runtime change belongs in a separate follow-up PR and needs an isolated
same-APK comparison. Do not infer gains by adding CPU durations to wall time.

| Order | Change | Evidence and acceptance criteria |
|---|---|---|
| 1 | Skip the separate guest startup cover on Android | Android already keeps its launcher visible until the desktop is ready. Remove this extra process and its socket wait, preserving media, bar/plugin and two-frame readiness. Compare actual handover and scheduler traces; retain native cover behavior. |
| 2 | Coalesce icon refresh requests | Three full system icon scans occur during startup. Route initial loading, app-list notifications and consumer requests through the existing debounce. Changes during a scan must queue a later pass; installs, removals and theme changes must still appear live. Measure scan count as well as handover. |
| 3 | Reduce QML loader filesystem work | Highest-priority lead for the remaining regression. The pinned Quickshell load patch scans the parent directory of every intercepted local QML file; its scanner checks a vector of `QDir` values. Measure filesystem operations and test a path-cache fast path while preserving directory aliases, reload behavior and dynamic plugins. This is a source-based hypothesis, not a proven explanation of all extra traced stops. |
| 4 | Consolidate nonessential package queries | Several `pacman` processes overlap shell startup. Identify consumers and cache invalidation first; preserve correct versions after upgrades and avoid delaying useful app behavior merely to improve the ready timestamp. |
| 5 | Isolate the compositor interval | About 0.84 s of traced regression precedes the main shell. Compare the graphics and host-runtime changes independently without mixing ABI cohorts. |

For the loader investigation, the pinned
[Quickshell packaging patch](https://github.com/omacom/omarchy-pkgs/blob/ba8cd4d884193a187bcc4f695488c78b2d8e0fa3/pkgbuilds/quickshell/load_qtquick_611.patch)
rewrites unversioned QtQuick imports to 6.11 to avoid the new `Color` singleton
collision. Removing its pragma is not a compatible fix: dynamic user plugins
still require that behavior. Prefer a corrected upstream package when available.

## Reproduce the analysis

Use the checked-in [Perfetto config](tools/startup-perfetto.pftxt) with
`record_android_trace`, start the intended APK after two seconds, and retain its
launch/readiness logs and before/after thermal status. Capture only a disposable
guest with a known artifact identity and a restoration plan. The config does not
install an APK, alter a guest or reboot a device.

With Perfetto trace processor v59.1:

```bash
trace_processor query --no-agent -f docs/omarchy/tools/startup-perfetto.sql startup.pftrace > scheduling.csv
```

Reject captures with missing or multiple start/ready markers, an ambiguous app
UID, any `trace_loss` row, or incomplete phase coverage. The accepted
[aggregate measurements](startup-perfetto-metrics.json) include trace SHA-256
identities, per-phase wall/CPU time and main-thread states. Raw traces and logs
remain local because they contain device paths and unrelated process metadata.

After each experiment, the exact reference APK and rotation settings were
restored and all 634 original configuration file hashes verified. This is one
tablet; no cross-device performance claim follows from these samples.
