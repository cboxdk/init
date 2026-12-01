# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [3.10.0] - 2026-11-17

### Added

- Opt-in circuit breaker for restarts (`global.restart_cooldown`, `restart_cooldown_max`).
  Once a process has spent `max_restart_attempts`, it is no longer given up for good: it is
  reported failed (readiness and health stay red) and, after the cooldown, gets one more start;
  a start that stays up for `restart_stability_window` closes the circuit, one that fails reopens
  it with the cooldown doubled up to `restart_cooldown_max` (default 10m). Unset, nothing
  changes. Seen in production: queue workers gave up during a one-minute Valkey outage and
  stayed down, unready, until the pod was restarted by hand.

### Fixed

- A restart whose backoff ends after the instance was stopped or scaled away is skipped
  instead of starting an instance nobody tracks.

### Security

- Built with Go 1.26.11 (GO-2026-6859, net/http).

## [3.9.2] - 2026-11-09

### Fixed

- A missing checkpoint is no longer treated as a failure. When the node has no
  checkpoint images to restore (node replaced or rebooted, images swept, pod
  moved), cbox-init cold starts the workload in place as before, but warm sleep
  now stays on and the next sleep takes a fresh checkpoint. It is logged at
  info with `cause=checkpoint_missing`. Previously this turned warm sleep off
  with "a checkpoint was lost", the same report as a real restore failure.
- A checkpoint the agent reports as incompatible (`checkpoint_incompatible`)
  also cold starts and keeps warm sleep on, at warning.
- A present checkpoint that will not load (`restore_abandoned`) now earns one
  fresh checkpoint before warm sleep turns off, and the disable says why.
- An agent answering `checkpoint_disabled` turns warm sleep off at once with
  `cause=agent_disabled`, instead of spending three attempts and three error
  lines on an answer that cannot change.
- A checkpoint or wake abandoned by its caller before the request was sent no
  longer counts as a failed dump or logs at error.
- "Workload unreachable after restore" was logged when no restore had happened;
  the message now says which.
- Registering with an agent that lacks stderr restoration or fencing support
  reported "snapshot control channel lost"; it now names what the agent lacks.
- Refusals to sleep say why: open connections and requests in flight,
  unconfirmed application work, no idle timeout, or why warm sleep is off.
- A restored process that exits is logged with why its exit status is unknown.

### Added

- `GET /api/v1/snapshot` and `cbox-init snapshot status` report why: `cause`,
  `level` and `message` for the most recent non-success outcome,
  `last_restore` (`restored` or `cold_start`), `disabled_cause` next to
  `disabled_reason`, and `last_event` with the agent's reason and, when the
  agent sends them, CRIU's exit status and log line. All fields are additive;
  existing fields keep their names. See the Management API docs for the cause
  codes.
- Failed snapshot actions answer with `cause` and the observed `snapshot`
  status next to `error`, instead of a bare "snapshot operation failed".
- The control protocol accepts optional `criu_exit`, `criu_log` and `detail`
  fields on an agent's `ERR` reply, and the `checkpoint_incompatible` reason.
  Agents that send only `reason` keep working.

## [3.9.1] - 2026-11-06

### Security

- Update `golang.org/x/net` to v0.62.0 to remove CVE-2026-78661 from
  distributed binaries; update the required x/sys and x/text dependencies.
  The image vulnerability gate checks embedded module versions independently of
  whether the affected HTML parser is reachable from cbox-init.

## [3.9.0] - 2026-11-06

### Added

- `cbox-init snapshot status|sleep|wake` and authenticated management API routes
  expose the qualified warm-tier coordinator. Manual sleep skips the idle timer
  but refuses active connections and unconfirmed PHP work. Status never wakes
  the workload; ambiguous operations retain PID-1 fencing. This checkpoints
  processes, not Kubernetes pods or billing capacity. A restricted Talos ARM64
  PHP-FPM fixture passed manual and traffic-triggered restore with unchanged
  container identity; other runtime profiles require their own qualification.

- Single-pool PHP images can opt into a native FPM check before checkpoint with
  `CBOX_SNAPSHOT_FPM_POOL=www`. Ongoing work after `fastcgi_finish_request()`
  defers sleep until the main pool is idle.

- Optional loopback observation proxy (`CBOX_SNAPSHOT_OBSERVE_LISTEN`) for the
  existing PHP baseimage FPM exporter. Probes never request restore or refresh
  customer idle time; open probes prevent checkpoint for up to five seconds.
  Real FPM/CRIU integration and exporter placement remain unverified; disabled
  by default.

### Fixed

- Bound sleep/wake lock waits by the caller's context and preserve checkpoint
  response deadlines through the API audit middleware.

- Fence ambiguous snapshot operations before cold recovery. A lost reply or
  timeout after sending CHECKPOINT/RESTORE now terminates container PID 1 (exit
  70), allowing the orchestrator to cold restart only after Linux has killed the
  old process namespace. A command that was never sent still allows in-place
  recovery. Prevents a late restore from racing a second writer. Warm tier now
  requires PID 1. Registration negotiates `fence=pid1-v1`; agent replies with
  `operation_uncertain` take the same fencing path. Stache's Talos lab has also
  exercised real CRIU disconnect, timeout and post-dump/pre-resume failures;
  this does not qualify arbitrary process trees or another platform.

- Keep the existing service proxy available when snapshot registration is
  unavailable or refused. Set `CBOX_SNAPSHOT_LISTEN=127.0.0.1:9001` with
  `CBOX_SNAPSHOT_UPSTREAM` to serve awake through that address even without an
  agent. The registered policy must match its port before sleep is enabled.
  Deploy this configuration with the client before upgrading an agent that
  requires the fencing capability.

- Keep sleeping workloads ready: pause health probes during CRIU checkpoints,
  cancel in-flight checks and reject stale results after restore. Report the
  aggregate checkpointed state to readiness; resume probing after abort, restore
  or cold recovery. Cold replacements must pass their own health check.

- Preserve stderr alongside stdout across CRIU restore. Snapshot registration
  sends both pipe descriptors and requires agent acknowledgment; incompatible
  agents leave the workload awake. Found by Stache's Talos/FPM log-continuity
  acceptance test. Requires a compatible snapshot agent.

### Fixed

- **A scheduled process runs as its `user` and `group`.** Both were dropped on
  the way from the process config to the scheduler's executor, so every
  scheduled job ran as cbox-init's own uid — root in the database images — no
  matter what `user:` (or `CBOX_INIT_PROCESS_<NAME>_USER`) said. pgBackRest
  refuses to run as root, so scheduled `pgbackrest backup` jobs failed every
  night with `[031]`. The executor now resolves the user and group at each run,
  as hooks and exec health checks do; one that cannot be resolved fails the run
  instead of running it as root.

### Changed

- **The Docker image is built by the same pinned Go toolchain as the release
  binaries.** `Dockerfile` used a floating `golang:1.27-alpine`, so the binary
  inside `ghcr.io/cboxdk/init` was built by a different Go version than the
  release assets for the same tag — v3.8.3's image carried go1.27.3 where its
  release binaries carried go1.26.10. Neither was vulnerable, but a version
  whose two published artifacts are built by different toolchains cannot be
  audited from the pin. The builder image is now `golang:1.26.10-alpine`, in
  lockstep with the `toolchain` line in `go.mod` and every `go-version` in CI;
  the comments in all three places name each other so a future bump cannot
  miss one.

## [3.8.3] - 2026-10-20

### Security

- **Rebuilt against a patched Go toolchain and a patched `golang.org/x/net`.**
  No behaviour change: the same code as 3.8.2. The 3.8.2 binaries were built by
  a floating `go-version: '1.26'`, which resolved to 1.26.8 on the day of the
  release and carried three denial-of-service advisories in the standard
  library — CVE-2026-78667 (`net/http`, crafted HTTP `Range` headers),
  CVE-2026-78669 (`net/http2`, excessive HTTP/2 SETTINGS frames) and
  CVE-2026-97031 (`crypto/tls`, multiple ECH outer extension references) — and
  the vendored `golang.org/x/net` v0.58.0 carried CVE-2026-78669 a second time
  in its own HTTP/2 implementation. cbox-init serves HTTP on all three of the
  metrics, readiness and management ports, so none of these were dead code.
  The toolchain is pinned to 1.26.10 and `golang.org/x/net` to v0.60.0, and
  every `go-version` in CI and in the release workflow is pinned to the same
  patch, so the toolchain that builds a release is the one the gate scanned
  rather than whatever the runner resolves that day.

## [3.8.2] - 2026-10-08

### Fixed

- **`1` and `0` in an environment override no longer turn into booleans.**
  Values were typed from their text with booleans tried first, so an integer
  field set to `1` — `CBOX_INIT_PROCESS_<NAME>_SCHEDULE_MAX_CONCURRENT=1`,
  `CBOX_INIT_GLOBAL_MAX_RESTART_ATTEMPTS=1` — failed to decode ("cannot
  unmarshal !!bool into int") and the container did not start, and a text
  field set to `1` or `0` became `"true"`/`"false"` (`..._USER=1` ran the
  process as a user named `true`). A value is now converted to the type of the
  field it sets; boolean fields still accept `1`/`0`.
- **A process's own `shutdown.timeout` is no longer cut off by
  `global.shutdown_timeout`.** The global value (default 30s) bounded the
  whole shutdown, so a worker given `shutdown.timeout: 1800` to finish its job
  was force-killed after 30 seconds. The shutdown (and a reload's stops) now
  waits at least `global.shutdown_timeout` and as long as the longest stop an
  enabled process asks for, up to 3600 seconds. `global.shutdown_timeout` /
  `CBOX_INIT_GLOBAL_SHUTDOWN_TIMEOUT` still sets the floor.

## [3.8.1] - 2026-09-24

### Fixed

- **An exit went unnoticed while something the process started still held its
  output.** `cmd.Wait()` also waited for every holder of the stdout/stderr
  pipe, so a service that crashed while a child it had backgrounded (or put
  in its own session, like PostgreSQL's backends) lived on was never
  restarted, and a stop whose SIGKILL had worked ended in "did not exit after
  SIGKILL" and exit 1. Supervised processes now write to a pipe cbox-init
  owns: the exit is acted on at once, output already written is drained for
  up to 1s, and what the lingering child writes afterwards is still logged.
  `kill_timeout` still measures the process itself. Also applies to
  `stdout: false`/`stderr: false`, which went through the same kind of pipe.
- **Hooks and scheduled jobs that leave something running in the background
  finish when they exit.** They used to wait for the background process to
  close the output it inherited — past their own timeout — so such a
  pre-start hook held container startup, and such a job counted as running,
  with every later run skipped as an overlap, for as long as it lived.
- **Release notes named Docker tags that do not exist.** They said
  `ghcr.io/cboxdk/init:vX.Y.Z`; images are tagged `X.Y.Z`, `X.Y`, `X` and
  `latest`, without the `v`. The copy-the-binary example now uses
  `COPY --from` the multi-arch image instead of always fetching amd64.


## [3.8.0] - 2026-09-24

### Added

- **`shutdown.kill_timeout`: how long to wait after `kill_signal` before
  SIGKILL.** The wait was a fixed 5s. PostgreSQL's immediate shutdown
  (`kill_signal: SIGQUIT`) waits those same 5s before SIGKILLing its stuck
  backends, so cbox-init SIGKILLed the postmaster first, orphaned the backends
  and exited 1 with "did not exit after SIGKILL". Default stays 5s; range
  0–600. API stops now budget for it too.
- **`user` / `group` on exec health checks and on hooks** (global hooks and
  `shutdown.pre_stop_hook`, YAML and `CBOX_INIT_HOOK_*_USER`/`_GROUP`). A check
  like `pg_isready` as `postgres` no longer needs gosu. Resolved each run; an
  unknown user fails the check or hook without running it — never as root.
  Rejected on tcp/http checks.
- **`logging.json.message_field` / `level_field`.** Unset, the message is taken
  from `message`, then `msg` — so Go daemons (slog, logrus, zap) get their
  message lifted instead of the whole raw line.

### Changed

- **`CBOX_ENGINE=postgres` no longer stops the container.** PostgreSQL (also
  `postgresql`) is recognised and left untuned: a notice is printed, nothing is
  written, and startup continues. Unknown engines still fail.
- **Asking to run as the user cbox-init already is needs no privileges.** A
  process, check or hook whose `user`/`group` match cbox-init's own identity no
  longer requests a credential switch, which failed with EPERM when cbox-init
  was not root.
- **Merged JSON log fields come out sorted by name.**

### Fixed

- **JSON log parsing wrote `time`, `msg` (and `level`, `process`,
  `instance_id`, `stream`) twice.** A child field that clashes with a key
  cbox-init writes itself is now kept as `app_<name>` (the child's timestamp
  becomes `app_time`).
- **Env overrides of nested process fields could create a phantom process.**
  `CBOX_INIT_PROCESS_DB_HEALTH_CHECK_COMMAND` was read as process
  `db-health-check`, field `command`. A process that exists now wins, and
  process overrides apply in a fixed order, so the result no longer depends
  on how the environment is ordered.
- **Docs:** `shutdown.signal`, `kill_signal` and the stop sequence are
  documented; `shutdown.timeout` was documented as inheriting
  `global.shutdown_timeout`, which it never did (default 30s); the
  non-existent `CBOX_INIT_PROCESS_<NAME>_PRIORITY` is gone; `CBOX_ENGINE`,
  `CBOX_WAKE_MODE` and `CBOX_ENGINE_CONFIG_PATH` are documented.


## [3.7.1] - 2026-09-24

### Fixed

- **Scale-down now actually drops the removed instances' series.**
  `RemoveInstanceMetrics` matched every metric on the `process` label, but
  `cbox_init_process_up`, `_start_time_seconds` and `_last_exit_code` carry
  the process name under `name`. A partial match on a label a metric does
  not have deletes nothing, so after scaling php-fpm from 10 to 2,
  `cbox_init_process_up{instance="php-fpm-9"}` sat at 0 forever and
  `process_up == 0` alerts fired on instances scaled away on purpose. Each
  metric is now matched on its own label key. `cbox_init_process_threads`,
  `_file_descriptors` and `cbox_init_resource_collection_errors_total` are
  now dropped as well; they were never in the list. `RemoveProcessMetrics`
  had the same mismatch and missed the health check histogram and counter
  and the desired-scale gauge. No label names changed.
- **Removing a process now drops its series.** `RemoveProcessMetrics` was
  never called, so a process removed through the API or dropped from the
  config by a reload kept `cbox_init_process_up` at 0 forever, and
  `process_up == 0` alerts fired for a process removed on purpose. Both paths
  now drop every series of the process and its resource-history buffers,
  including history kept for instances that exited on their own. A reload
  cleans up only once it commits: a reload that fails and rolls back brings
  the process back with its counters intact.
- **Lowering `scale` through a reload or an API edit drops the old
  instances' series.** Both paths replace the process's supervisor, and the
  cleanup only ran for a live scale-down, so after editing `scale: 10` to
  `scale: 2` instances 2-9 stayed at `cbox_init_process_up` 0 (with their
  last CPU and memory readings) forever. The manager now keeps only the
  series of the instances the new supervisor runs.
- **Turning a process into a scheduled task drops its series.** A scheduled
  task exports no process metrics, but the supervisor it replaced left
  `process_up` at 0, `desired_scale` at its old value and the last
  health check status behind, so `process_up == 0`, scale-drift and health
  alerts fired for good.

### Documentation

- The metrics reference now lists the exact label set of every
  `cbox_init_` metric, explains `name` vs `process`, and notes that
  Prometheus' default scrape config renames the `instance` label to
  `exported_instance`. Examples that queried lifecycle metrics with
  `process=`, or used metrics that do not exist
  (`cbox_init_manager_uptime_seconds`, `cbox_init_hook_execution_seconds`,
  `cbox_init_hook_failures_total`), are corrected.

## [3.7.0] - 2026-09-11

### Changed

- **Boot-profile CPU cap: 2.5 workers per core (was 4).** Measured at
  8 CPUs: the 4x cap booted 32 workers and lost to a 20-worker competitor
  on every PHP axis (Laravel 2291 vs 2426 rps); at a matched 20 the same
  stack won (2543). The 2-CPU sweep agrees (Laravel optimum 4-6 workers).
  Pure-CPU work wants ~1x and IO-heavy ~5x - that spread is the runtime
  tuner's job; the boot profile now starts in the sane band instead of at
  the memory ceiling. Bursty profile's spare ceiling nudged 0.70 -> 0.75
  so its spike-headroom character survives the smaller pools.


## [3.6.0] - 2026-09-10

### Fixed

- **Shutdown now waits for dependents before signalling their dependencies.**
  The reverse-dependency order was computed and then discarded: every stop
  launched as a parallel goroutine, so nginx and php-fpm received their
  signals within the same microsecond and nginx kept accepting requests its
  backend could no longer serve. Measured on the php-baseimages stop
  benchmark: 502s and connection resets for ~3% of in-flight traffic in the
  `docker stop` window. Shutdown now proceeds in reverse-dependency LEVELS
  (parallelism survives within a level); pinned by a regression test in
  which the dependent drains 500ms and the dependency's signal must land
  after its exit.


## [3.5.0] - 2026-09-10

### Added

- **Embedded fpm-tune bumped to v1.3.0.** A CPU-saturated pool now converges
  to its MEASURED parallelism instead of being held oversized: the tuner
  reads the cores the pool actually drives from kernel tick deltas and cuts
  `pm.max_children` to cores x headroom (cboxdk/fpm-tune#18, closes #14).
  Verified end-to-end embedded in this binary: a 24-worker pool saturating
  2 cores was cut to 4 at the trust point - +25% throughput, fifteen stable
  measurement windows, a single resize event in 46 minutes. The regime
  choice is visible in the logs (`agg_cores`, `agg_busy`,
  `saturation_measured` on the CPU-bound line).

## [3.4.0] - 2026-09-09

### Added

- **Embedded fpm-tune bumped to v1.2.0.** The CPU ceiling now works for
  fast requests: the tuner computes an aggregate CPU shape from worker
  tick deltas whenever per-request sampling is blind (requests under
  50ms, or a pool so saturated no worker is idle at scrape time -
  cboxdk/fpm-tune#14). Verified end-to-end embedded in this binary: a
  3ms-request flood that always left `cpu_readings` at 0 now classifies,
  the ceiling engages, and the pool holds its size through 100s of
  saturation.

## [3.3.0] - 2026-09-09

### Added

- **Embedded fpm-tune bumped to v1.1.0.** A pool that queues while the
  host's CPU is full is now HELD at its current size instead of grown -
  the tuner no longer trades 16% CPU-bound throughput for workers no core
  can run (cboxdk/fpm-tune#15). Verified end-to-end: 90s of saturated
  CPU load, pool steady, throughput equal to the untuned default.
- **`initial_delay` no longer defaults to 5 seconds.** An unset delay now
  means "probe immediately" - the old silent default made every container's
  readiness gate sleep 5s before the FIRST health probe, which was the
  single largest component of cold start (php-fpm listens ~50ms after
  start; nginx then waited out the delay on the dependency chain). An
  explicitly configured `initial_delay` is honored unchanged, and
  fast-start probing (below) keeps failure semantics on the steady-state
  schedule.
- **Fast-start health probing.** Until a process's first successful health
  check, the monitor probes every 250ms instead of waiting the steady-state
  period - php-fpm listens ~50ms after start, and losing the race against
  the immediate first probe used to cost a full period (5s in the shipped
  images) of container cold start. Failure semantics are unchanged: at most
  one failure is counted per period (the extra discovery probes are silent),
  so a never-up process is declared unhealthy on exactly the old schedule.
  Restarted instances get the same fast discovery. Measured on the
  php-baseimages benchmark: the dependency gate between php-fpm and nginx
  dropped from ~5.0s to sub-second.

- **`fpm_tune.cpu_ceiling` and `fpm_tune.cpu_headroom`.** The embedded
  autotuner sizes pools to the memory budget; on CPU-bound workloads that
  oversubscribes the CPU and costs throughput (measured: a 2-CPU container
  ran 30% faster at 4 workers than at the 21 the memory budget allowed).
  fpm-tune has always had the mechanism (the standalone `--cpu` flag);
  the embedded runtime now exposes it: `cpu_ceiling: true` caps each pool
  at its measured CPU fill times `cpu_headroom` (default 2.0). Also
  settable as `CBOX_INIT_GLOBAL_FPM_TUNE_CPU_CEILING` / `_CPU_HEADROOM`.

## [3.2.0] - 2026-09-07

### Added

- **One metrics endpoint for the whole container ([#135]).** The main
  `/metrics` response can now tell the complete story in a single scrape:
  - The embedded runtime PHP-FPM autotuner's `fpm_tune_*` series always
    appear on the main endpoint while the tuner runs — no second listener
    required. `fpm_tune.metrics_addr` stays as an optional extra listener
    for standalone-tool parity.
  - `global.metrics_federate` declares local exporters whose exposition is
    appended to every scrape (per-source timeout and TTL cache, 8 MiB body
    cap). Each source contributes `cbox_init_federate_up{name}`; one that is
    down degrades to 0 there instead of failing the scrape. URLs are
    validated to loopback only — federation merges exporters inside the
    container, it is not a proxy.
  - With federation enabled the endpoint serves the plain-text exposition
    format unconditionally, since federated bodies are appended verbatim.
  See `configs/examples/metrics-federate.yaml` and
  [Prometheus Metrics](docs/observability/metrics.md).

[#135]: https://github.com/cboxdk/init/issues/135

### Fixed

- **Symfony apps are now detected on a fresh deploy.** Framework detection
  required `var/cache` to already exist — but `var/cache` is exactly what
  the permission setup creates, so a fresh Symfony deploy (or a bind mount
  without `var/`) was classified as generic and never got its cache
  directory. Detection now corroborates `bin/console` with `symfony.lock`
  or a `symfony/framework-bundle` composer dependency instead. Laravel
  detection gained the same corroboration (`artisan` plus composer
  dependency or `bootstrap/app.php`), so a stray file named `artisan` no
  longer triggers Laravel permission handling.

## [3.1.2] - 2026-09-04

### Fixed

- **Boot autotune no longer crash-loops small containers ([#133]).** When a
  container's memory limit could not fit the selected PHP-FPM profile, the boot
  calculator exited PID 1, so any image with a baked default profile (for example
  `PHP_FPM_AUTOTUNE_PROFILE=medium`) crash-looped at boot below ~512MB. The
  calculator now clamps to the largest worker count that fits (down to one worker),
  warns naming the profile and the smallest limit that would run it, and boots; the
  embedded runtime autotuner refines the number from there. Set
  `global.autotune_strict: true` (or `PHP_FPM_AUTOTUNE_STRICT=1`) to keep the
  fail-hard behavior. The pre-check minimum and the sizing now use one shared memory
  model, so the reported minimum is a limit that actually boots.

[#133]: https://github.com/cboxdk/init/issues/133

## [3.1.1] - 2026-09-04

### Changed

- **Pin the embedded autotuner to fpm-tune v1.0.0.** The runtime PHP-FPM
  autotuner added in 3.1.0 was built against a v0.1.0 beta; it now tracks
  fpm-tune's stable 1.0 release. No behavior change for the embedding: the serve
  API it uses is unchanged.

### Fixed

- **The release smoke test no longer uses an unsupported `priority` field.** The
  release workflow's post-build check wrote a process config with `priority`, a
  field the schema does not have (processes order by `depends_on`), so strict
  decoding rejected it and the check failed on every release. Removed it from the
  smoke-test config and the release-notes example.

## [3.1.0] - 2026-09-04

### Added

- **A built-in runtime PHP-FPM autotuner.** Until now cbox-init sized php-fpm
  only once, at boot, from a static workload profile, and never touched it again
  as traffic changed. The new `global.fpm_tune` block embeds
  [fpm-tune](https://github.com/cboxdk/fpm-tune): it measures live per-worker
  memory (PSS, which does not double-count shared OPcache), sizes each pool on the
  p95 hybrid, and in apply mode rewrites a pool drop-in and reloads php-fpm with
  SIGUSR2 (a graceful reload, never a restart). Every change is validated against
  a throwaway copy, written atomically, and rolled back if the master does not
  come back. The boot calculator stays as the seed: it gives php-fpm a sane
  `pm.max_children` before it starts, and the loop owns the number from there. It
  runs as a background service tied to the serve lifecycle and is stopped before
  php-fpm is drained on shutdown. Apply mode is the default; set `mode: advisory`
  to observe and only recommend. See
  [PHP-FPM Auto-Tuning](docs/configuration/php-fpm-autotune.md) and
  `configs/examples/php-fpm-autotune.yaml`. A container integration test
  (`make test-e2e-fpm-tune`, run in CI) exercises the whole chain: discover,
  enable the status page, size, resize under load, and reload without changing the
  master pid.

## [3.0.0] - 2026-08-27

### Added

- **An integration test that actually runs cbox-init as PID 1.** The existing
  integration images run it as a child of the test shell, so nothing exercised
  the behavior that only exists at PID 1. The new image makes cbox-init the
  entrypoint and asserts it: PID 1 is cbox-init, and an orphaned grandchild
  (double-forked, re-parented onto PID 1) is adopted and reaped. The zombie check
  reads process state from `/proc/<pid>/stat` — the previous check grepped
  `cmdline`, which is empty for a zombie and so could never find one.

- **An OpenAPI 3.0 spec for the management API.** Every endpoint — process
  lifecycle, scaling, per-process signal, logs (incl. the SSE stream), schedule
  control, config save/reload, metrics and oneshot history — is now described in
  `docs/observability/openapi.yaml`, with auth, parameters, request bodies and
  status codes. Load it into Swagger UI/Postman or generate a client from it.
  (DX-6)

- **Benchmarks for the hot paths.** The repo had a `make bench` target but no
  benchmarks, so there was no baseline to catch a performance regression.
  Added benchmarks for `TimeSeriesBuffer.GetRange`/`Add` (the resource-history
  read/write — `GetRange` now shows a single allocation, locking in the O(n)
  fix) and `ProcessWriter.Write` (the per-child log path, incl. cross-write
  partial-line assembly). (PERF-9)

- **Per-process signal action.** `cbox-init signal <process> <signal>` (and
  `POST /api/v1/processes/{name}/signal` with `{"signal":"SIGHUP"}`) delivers an
  operational signal to a single service's process group — an nginx config
  reload (`SIGHUP`), php-fpm log reopen (`SIGUSR1`) or graceful reload
  (`SIGUSR2`) — without touching the rest of the stack. The signal accepts the
  `SIGHUP` or bare `HUP` spelling; an unknown name is rejected with 400.
- **cbox-init now behaves like an init on the signal plane.** Previously only
  SIGTERM/SIGINT/SIGQUIT were handled (all as shutdown) and every other signal
  was dropped, so `docker kill -s HUP` was a silent no-op. Now:
  - **SIGHUP** reloads the configuration (works with or without `--watch`).
  - **SIGUSR1 / SIGUSR2** are forwarded to every managed process group, so
    operators can drive nginx reloads and php-fpm log reopen / graceful reload
    with `docker kill -s USR1|USR2 <container>`.
  - When cbox-init is **not PID 1** (a `docker run --init` wrapper, a shell
    entrypoint, or a Kubernetes pod sharing the PID namespace with the pause
    container), it now registers as a **child subreaper**
    (`PR_SET_CHILD_SUBREAPER` on Linux) so orphaned grandchildren still
    re-parent onto it and its zombie-reaping and restart guarantees keep
    applying. The startup log states which mode it is running in.

- Global lifecycle hooks can be defined entirely via environment variables —
  `CBOX_INIT_HOOK_<TYPE>_<N>_<FIELD>` (e.g. `CBOX_INIT_HOOK_PRE_START_0_COMMAND=php,please,stache:warm`)
  — so docker-compose/k8s deployments on prepared base images need no YAML
  mount for warmup or migration hooks. Env-defined hooks append after
  YAML-defined ones, ordered by index; `ALLOW_FAILURE` is accepted as the env
  spelling of `continue_on_error`. (#33)
- `COMMAND` env overrides (hooks and processes) accept a comma-separated list
  alongside the existing JSON-array form.
- Hooks are validated at config load (command required, non-negative
  timeout/retry/retry_delay) and unnamed hooks get a stable default name
  (`pre-start-0`, …) so logs and metrics always carry a hook identity.
- Hook execution logs carry structured `type`, `duration_seconds` and
  `exit_code` fields.

- The supply-chain gate the sibling packages run: `govulncheck`, a deterministic
  CycloneDX 1.5 SBOM (`tools/sbomnorm`) and a dependency license check
  (`tools/licensecheck`), plus gofmt and `go mod tidy` drift checks. CI had none
  of these, so nothing would have reported a vulnerable dependency or a
  non-permissive licence. 63 dependencies, all permissive.
- `make check` runs the whole gate locally, identical to CI.
- `bodyclose`, `errorlint` and `misspell`, added one at a time per this repo's
  own linter policy after fixing everything they surfaced.

- A documentation config drift gate: `tools/check-doc-configs.sh` (and
  `make check-configs`, wired into CI as the "Config examples" job) validates
  every `configs/examples/*.yaml` with `check-config`. Those files back the
  examples throughout `docs/`, so a config that references a removed or
  misspelled key now fails CI instead of silently misleading a reader.

### Changed

- **BREAKING: REST log responses now use the same field names as the SSE
  stream.** `GET /api/v1/logs` and `GET /api/v1/processes/{name}/logs`
  serialized Go field names (`Timestamp`, `ProcessName`, `InstanceID`) while
  `/logs/stream` emitted `timestamp`, `process`, `instance` — two parsers for one
  concept. Both now emit the stream's spelling, from a single shared type, and
  the OpenAPI spec documents it. Consumers of the REST log endpoints must update
  their field names.
- **A oneshot can no longer be configured with `restart: on-failure`.** A
  oneshot's exit is handled by the completion path, which never consults the
  restart policy, so the setting silently did nothing — it is now rejected at
  config load with a pointer to `restart: never`.

- **Shared, typed DTOs for the API's data responses.** The server built the
  process-list, process-detail, logs, and oneshot-history responses as ad-hoc
  `map[string]any`, and the client decoded each into a separate anonymous struct
  — no compile-time link between the two, so a field rename could silently break
  the client. These four shapes now live once in a new `internal/apitypes`
  package that both the server and the client import. Wire format unchanged.
  (STYLE-3, STYLE-5)

- **The API client is now SDK-quality.** `internal/apiclient` hand-rolled the
  same request/response/error block in ~15 methods, with inconsistent error
  messages that dumped raw JSON into CLI output. All methods now go through a
  single `do()` helper, and a non-2xx response surfaces as a typed `*APIError`
  carrying the HTTP status and the server's `error` message (matchable with
  `errors.As`) instead of a raw body. Behavior is unchanged; the file shrank from
  612 to 364 lines. (DX-7)

- **A oneshot now gates its dependents on completion, not on fork.** A oneshot
  process with no health check was marked "ready" the instant it started, so a
  process with `depends_on: [migrate]` began before the migration finished —
  breaking the canonical migrate-then-serve ordering. A oneshot is now ready only
  when it exits 0; its dependents wait for it (bounded by `dependency_timeout`),
  and if it fails they do not start. Long-running processes with no health check
  are unaffected (ready as soon as they run). This is a behavior change for
  configs that depend on a oneshot. (PID1-9)

- **The coverage claim is now enforced.** CLAUDE.md states the project targets
  >80% coverage, but nothing checked it and the Codecov upload had no
  configuration or threshold. `make check` (and CI) now runs a `cover-check`
  step that fails if total statement coverage drops below a floor
  (`COVERAGE_FLOOR`, currently 78% — a regression backstop below the 80%+ goal),
  and a `codecov.yml` sets the project/patch targets. (TEST-9)

- **Lifecycle hook types are now constants, and the four execution blocks share
  one helper.** The manager ran pre-start / post-start / pre-stop / post-stop
  hooks through four near-identical copy-pasted loops, each passing a bare string
  (`"pre_start"`, …) that becomes a Prometheus label — a typo would silently fork
  the metric series. Hook types are now `hooks.Type` constants used everywhere
  (manager and the per-process pre-stop hook), and a single `runHooks` helper
  handles all four lists with the correct fatal/non-fatal semantics. No behavior
  change. (STYLE-7)

- **`schedule_max_concurrent` is documented honestly and warns when misused.** The
  field advertised "> 1 allows parallel runs", but scheduled executions are always
  serialized (an overlapping run is skipped), so a value above 1 never had any
  effect. The comments now say so, and `check-config` emits a suggestion when a
  process sets `schedule_max_concurrent > 1`. The field is retained (existing
  configs keep loading) for a future parallel mode. (CONC-15)
- **The manager start-time metric is emitted from `Start()`, not the constructor.**
  `NewManager` wrote a global Prometheus gauge as a construction side effect, so
  merely building a manager for a dry-run or config check mutated global metric
  state. The write now happens when the manager actually starts. (ARCH-9)
- **Internal cleanup: removed dead code and duplication (no behavior change).**
  Deleted `cmd/helpers.go` and its tests — ~170 lines of exported helpers with
  zero production callers (a `package main`, so nothing could import them), whose
  `ResolveConfigPath` also disagreed with the config-path resolver `serve.go`
  actually uses. Replaced two identical package-local `contains` helpers
  (`internal/config`, `internal/deps`) with the standard library's
  `slices.Contains`, and swept the remaining `interface{}` type literals to the
  modern `any` spelling across the tree. (ARCH-8, STYLE-9)

- **BREAKING: the management API now binds loopback by default.** `api_host`
  defaulted to empty, meaning all interfaces — enabling the API with no
  `api_auth` and no `api_acl` served the full control plane (add/stop processes,
  save/reload config) unauthenticated on `0.0.0.0:9180`. `api_host` now defaults
  to `127.0.0.1`, and configuration validation **refuses to start** an API bound
  to a non-loopback interface without either a bearer token (`api_auth`) or an IP
  ACL (`api_acl`). To expose the API deliberately, set an explicit `api_host`
  (e.g. `0.0.0.0`) *and* configure auth or an ACL. The local Unix socket and
  loopback binds are unaffected; `metrics_host` is unchanged (Prometheus scrapes
  it on the pod/container IP).

- Moved `docker-compose.yaml` and `kubernetes-deployment.yaml` out of
  `configs/examples/` into a new `deploy/` directory. They are deployment
  manifests, not cbox-init configs, so keeping them in the examples glob would
  have made the drift gate above either wrong or littered with special cases.

### Fixed

- **X-Forwarded-For could be forged to bypass the IP ACL.** The header was read
  leftmost-first, but every standard proxy *appends* the peer it saw (nginx's
  `proxy_add_x_forwarded_for`, HAProxy, ingress-nginx). A client sending
  `X-Forwarded-For: 10.0.0.1` therefore produced `10.0.0.1, <client>` and the ACL
  believed the forged half — so any client could name its own source address and
  walk through an allow-list. It also gave the rate limiter a fresh bucket per
  forged value and wrote the forged address into the audit log. The chain is now
  walked right-to-left, discarding hops that are themselves trusted proxies; the
  walk stops at a malformed entry, is capped at 32 hops, and falls back to the
  peer when every entry is a trusted proxy.
- **`client_auth: verify` without `ca_file` accepted any publicly-issued
  certificate.** `ClientCAs` stayed nil, and Go then verifies client certificates
  against the system root pool — the opposite of what mTLS was configured for.
  The combination is now refused. Separately, `ClientCAs` was snapshotted when
  the handshake config was built, so certificate auto-reload never reached the
  listener and a rotated CA stayed trusted until restart.
- **An unrecognised `acl.mode` allowed everyone.** A typo — `"Allow"`,
  `"whitelist"` — fell through to deny-mode semantics, which with an empty
  `deny_list` means no restriction at all. Now rejected at load, for both
  `api_acl` and `metrics_acl`. `deny_list` is also honored in allow mode, so
  "allow this subnet except this host" no longer silently allows the host.
- **The metrics server served metrics after failing to build its ACL.** Process
  names, command lines and resource figures went to everyone, from a config that
  asked for an allow-list. It now refuses to start, as the API server already did.
- **A process entry with an empty body crashed PID 1.** `processes:\n  app:`
  decodes to a nil process, which was dereferenced while applying defaults —
  segfaulting at boot, and in the watcher's reload goroutine on a container that
  had been running for weeks. It is now a clear validation error, and the reload
  handler runs under a recover so no config can take the container down.
- **A retried stop reported success and orphaned the live process.**
  `stopInstance` short-circuited on any state other than running, and a failed
  stop leaves the instance *stopping* — so the second call returned nil and the
  caller dropped a still-running process from its list. `rollbackReload` retried
  automatically, so no operator action was needed to hit it.
- **A client disconnect no longer force-kills the workload.** The graceful wait
  selected on the caller's context, which for an API request dies the moment the
  client goes away — Ctrl-C on `cbox-init stop`, a curl timeout or an ingress
  read timeout SIGKILLed a queue worker mid-job. Only a deadline shortens the
  window now. The API's flat 30s cap also truncated any larger configured
  `shutdown.timeout`.
- **Editing a scheduled process turned it into a permanent daemon.** The update
  path did not know that a scheduled process belongs to the scheduler, so
  changing a cron expression built a long-running supervisor *and* left the job
  registered: a nightly task became a continuous restart loop that also still
  fired on schedule. The same path ignored `initial_state: stopped`.
- **`schedule_timezone` never took effect.** The timezone-bound schedule was
  parsed and stored, and then the raw expression was registered instead, so the
  cron entry used the container's local time. A job set to `America/New_York`
  fired at 03:00 UTC rather than 08:00.
- **Secrets with a frontend prefix were served in cleartext.** The exemption for
  `VITE_`/`NEXT_PUBLIC_`/`MIX_` variables ran before the secret-word check, so
  `VITE_DB_PASSWORD` and `NEXT_PUBLIC_API_SECRET` were returned unmasked. The
  exemption now yields to an unambiguous secret word while still keeping
  genuinely publishable values readable.
- **`--watch` was a no-op for a symlinked config on Linux.** `filepath.Abs` does
  not resolve symlinks, so the directory watch landed on the link's directory —
  the shape produced by a mounted volume or a Kubernetes ConfigMap. Both
  directories are watched now.
- **Successful privileged API actions left no audit trail.** Only refusals were
  recorded, so a caller holding a valid token could stop every process and
  rewrite the config invisibly. State-changing requests that succeed are now
  recorded with the caller's address, resolved through the same ACL path the
  access decision used.
- **`health_check.timeout` above 5 seconds was ignored.** The HTTP checker had a
  hardcoded 5s client timeout that always won, which made the documented remedy
  for a slow endpoint inert — a `/health` taking 6-10s under load flapped into a
  restart loop whatever the config said.
- **`restart: never` plus a liveness check killed the workload for good.** The
  unhealthy instance was SIGKILLed regardless of policy, and nothing brought it
  back, so one failed probe ended the service for the life of the container. It
  is now reported and left running, which is what the documentation describes.
- **Post-stop hooks were skipped after a slow shutdown.** They ran on the context
  that had just bounded the process teardown, so when stopping the workload
  consumed the shutdown budget — the case the timeout exists for — every hook
  failed before fork and its cleanup was silently dropped.
- **Autotune wrote a Percona config that guaranteed an OOM kill.** Below roughly
  384MB the buffer pool chunk size exceeded the whole memory budget and the floor
  raised the pool back above the container limit: 128MB of pool plus a 64MB
  reserve in a 128MB container. `max_connections` had the same shape, its floor
  of 25 discarding the memory-derived cap for every container at or below 1GB.
- **A process defined purely from the environment was never enabled.** The
  `enabled: true` default was applied before the `CBOX_INIT_PROCESS_*` overrides
  ran, so a process created by those overrides kept `enabled=false` and was
  silently skipped.
- **A panicking scheduled job was retired silently.** Its state was left as
  *executing*, and the overlap check then refused every later run.
- **The readiness file was recreated after shutdown began.** An evaluation racing
  `Stop` rewrote the file, so a file-based probe kept routing traffic to a
  container that was tearing itself down.
- **The multiline log timeout never fired without further output.** It was only
  evaluated on write, so a worker that logged a fatal error and then went quiet
  kept it buffered — invisible in `docker logs`, the API and the TUI.
- **A config `check-config` accepted could fail to boot.** `tracing_exporter`
  advertised five values and defaulted endpoints for four; the provider supports
  two, so `serve` exited 1 at startup. `tracing_sample_rate: 0.0` also produced
  100% sampling rather than none.
- **TUI: action keys operated on rows that were not on screen.** Selection was
  not tab-aware, so `+`/`-`, `s`, `p` and `t` on the view-only Oneshot and System
  tabs acted on a process the operator could not see. `r`/`x` in the detail view
  armed a confirmation nothing drew — the UI looked hung, `q` did not quit, and
  Enter acted with no prompt. The wizard could not accept `q` or `?`, so typing
  its own suggested command aborted it.
- **Scaffold presets generated another framework's commands.** The `symfony`
  preset emitted Laravel's `artisan queue:work`, which crash-looped from first
  boot; nginx's document root was wrong for WordPress, Drupal and Magento, hidden
  by a `/health` stub that always answered 200; and the generated config was
  installed at a path cbox-init never reads.
- **Nine documented configuration keys did not exist.** Because loading rejects
  unknown keys, an operator copying a documented snippet got a container that
  would not start. All 204 config snippets in `docs/` are now checked against the
  real loader.
- **An expired TLS certificate loaded silently**, leaving clients to fail the
  handshake with nothing in the server log to explain it.

- **`docker stop` is honored while the container is still starting.** Shutdown
  signals were registered before startup but only consumed after it finished, so
  a SIGTERM arriving during a slow start — a dependency wait, a long migration —
  sat unhandled: the container ignored `docker stop` until it either finished
  starting or was SIGKILLed when the grace period expired. A signal during
  startup now aborts it and shuts down cleanly (measured: `docker stop` returns
  in under a second instead of hanging for the dependency timeout).
- **A failed startup stops the processes that did start.** Startup failures
  exited immediately, so processes already running were never asked to stop —
  they were torn down abruptly when PID 1 exited, skipping their shutdown
  signal, pre-stop hooks and grace period.

- **Log-level detection no longer overrides a level the application stated.** An
  explicit `{"level":"info"}` was indistinguishable from the "assume info"
  fallback, so pattern matching re-labelled the line — an info message mentioning
  the word "error" was promoted to error, against the application's own
  classification. Detection now runs only when the line did not state a level.
- **Requesting a negative number of log entries no longer panics.**

- **A deleted readiness file is recreated.** The file was written only when
  readiness *changed*, so one removed from underneath the container — by a tmpfs
  cleaner, a sidecar, an operator — was never restored, and the container looked
  not-ready to a file-based probe for the rest of its life with nothing in the
  logs to explain it. Readiness is now reconciled on every evaluation.
- **Readiness handles a disabled configuration without panicking.** Creating and
  removing the readiness file dereferenced the config unconditionally, although a
  nil config (readiness disabled) is documented as supported. An empty path —
  documented as "no file" — is now honored too.

- **A process that omits `enabled` now starts, as documented.** The field
  documents a default of `true`, but it decoded to the zero value — so a process
  defined with a command and no `enabled` was silently skipped, and a config
  could start a container with no workload at all. An explicit `enabled: false`
  is still honored.
- **`logging.stdout: false` is respected.** The same unset-versus-false
  ambiguity meant an explicit `false` was indistinguishable from omitted and the
  defaulting turned the stream back on, so a process configured to suppress
  stdout still logged it.
- **Signalling a process can no longer hit every process in the container.** If a
  child's process group resolved to the init group, the group signal became
  `kill(-1, …)` — "every process this may signal", which as PID 1 means the whole
  container, including cbox-init itself. That path now signals just the process.

- **A noisy process can no longer OOM the container through the log buffer.** The
  per-process ring buffer was bounded by entry count, not size, and a single
  entry can be large — newline-free output is flushed at a 64KB threshold, and
  multiline buffering can hold a whole stack trace. At 1000 entries that reached
  hundreds of megabytes per instance, so an app dumping a base64 blob or a long
  `var_dump` could grow PID 1 until the cgroup killed the container. Retained
  messages are now truncated (with a marker); the full line still goes to stdout
  and to live log subscribers.
- **A burst of config writes now reloads the final version.** Debouncing fired on
  the *first* event of a burst and ignored the rest, so an editor or generator
  that writes a file in several steps had an intermediate version loaded and the
  final write — the one that mattered — never loaded at all. Debouncing is now
  trailing-edge, and a pending reload is cancelled when the watcher stops.

- **`schedule_timezone` is finally honored, and IANA names work.** The cron spec
  was parsed with the process's local time, so the setting was stored and then
  ignored: a job configured with the documented default `UTC` fired at the
  container's local time, and any image that sets `TZ` ran every nightly job at
  the wrong hour. The timezone is now bound to the schedule. Validation also
  accepts IANA names like `Europe/Copenhagen` — the documentation has always
  shown them, while validation rejected everything except `UTC` and `Local`, so
  the documented example refused to start. The zone database is embedded in the
  binary, so names resolve even on images that ship no tzdata.
- **A panic in a scheduled job no longer kills the container.** The cron runner
  had no recovery, so a panic anywhere reachable from a tick — the executor, a
  redaction pattern, the log pipeline — propagated out of its goroutine and took
  PID 1 down with it. Panics are now recovered and logged, as they already were
  for supervised processes.
- **Scheduled job output is no longer published unredacted.** Output was written
  both through the log pipeline (which applies `logging.redaction`) *and* straight
  to the container's stdout, so a job printing a secret had it masked in the API
  and TUI and leaked verbatim to `docker logs`. It now goes through the redacting
  pipeline only, like every long-running process.

- **`/readyz` reports not-ready as soon as shutdown begins.** Stopping the
  readiness manager removed the readiness file but left the HTTP endpoint
  answering `"ready": true` for the entire graceful-shutdown window (the server
  outlives the manager). A file-based probe correctly went not-ready while an
  `httpGet` probe kept the pod in the Service endpoints — routing traffic into a
  container whose processes were being terminated.
- **A dependency on a disabled process no longer refuses to boot.** Disabling a
  service is the ordinary way to switch it off, and `check-config` accepts it —
  but the dependency graph treated the disabled process as non-existent and the
  container failed to start at all. Edges to disabled processes are now dropped
  (startup skips them anyway); a dependency that does not exist at all is still
  an error.
- **A repeated `depends_on` entry no longer aborts startup with a bogus cycle
  error.** In-degree was counted per entry but decremented per dependency, so
  `depends_on: [db, db]` left the process permanently blocked and startup failed
  with "graph contains cycle" for a graph that has none.

- **A successful hook, health check or job is no longer reported as failed.** The
  PID-1 reaper collected the child and *then* took the lock to stash its status,
  so the supervisor's own `Wait()` could see the child gone and check for a
  status before it was recorded — reporting a successful run as a failure. That
  meant a *passing* exec health check could trigger a restart and a *successful*
  pre-start hook could abort container startup. Measured at ~7% under a tight
  reaper; the wait-and-stash is now a single atomic step, along with the
  symmetric start-and-register (a child that exited instantly could be reaped
  before it was registered). The checkpoint drain, which runs its own wildcard
  wait, now hands statuses to the same place instead of discarding them.
- **A crashing process's last log line is no longer lost.** Output waiting for
  its newline was never flushed when a process exited, so an unterminated final
  line — the usual shape of a crash message, and with multiline enabled the whole
  buffered stack trace — was dropped. Exactly the log needed to debug a crash
  loop. The writers are now flushed when the process exits.

- **A health-check typo no longer kills the container.** `health_check.period: -1`
  (or `0`) reached `time.NewTicker`, which panics on a non-positive interval — in
  a goroutine, so it took PID 1 and the whole container down. Config validation
  now rejects negative periods, timeouts, delays and thresholds and an unknown
  `mode`, and the health loop falls back to a default period rather than panicking
  if one reaches it anyway (a process added through the API, say).

- **`--watch` no longer stops working after the first save.** The config watcher
  watched the file's inode, but almost every way of editing a config replaces the
  file rather than writing in place — vim, `sed -i`, `helm upgrade`, a Kubernetes
  ConfigMap update. On Linux the watch died with the replaced inode, so hot
  reload silently became a no-op after one edit (macOS happened to survive it,
  which is why it never showed up in local testing). The watcher now watches the
  containing directory and filters to its own file, and treats an atomic replace
  as a change.
- **Log rotation no longer kills log capture.** Rotation renamed the live file
  and created a new one, but any writer holding the file open — php-fpm, nginx,
  Monolog — keeps writing to the renamed inode. Everything it logged after the
  first rotation vanished from the tailed file, while the rotated file grew past
  the size cap forever. Rotation now copies and truncates in place, so existing
  descriptors stay valid. A `max_size` of 0 no longer rotates on every write.
- **A log tailer no longer replays its whole file when a sibling changes.** The
  tailer watches its file's directory, but acted on events for *any* file in it —
  so an unrelated file being removed (a daily-log prune, an external logrotate)
  made it reopen and re-read from the start, replaying the entire log into the
  pipeline. Events are now filtered to the tailed file.

- **Concurrent connections to a sleeping workload no longer cold-start it.**
  Every connection arriving while the warm tier was asleep called into the wake
  path, and each one issued its own restore. Restores after the first ran against
  an already-restored tree, and the agent answering "images missing" (a restore
  consumes them) counted as unrecoverable — cold starting a perfectly healthy
  workload and discarding the state the warm tier exists to preserve. A browser
  opening several connections at once was enough to trigger it. Waking is now
  single-flight.
- **An abandoned wake no longer breaks the control channel for everyone.** A
  caller whose deadline had already expired still wrote to the agent socket; the
  write failed on the past deadline and latched the channel permanently broken,
  so every later checkpoint or restore failed against a healthy agent. An expired
  caller context is now recognised as the caller's own problem before the channel
  is touched.

- **A process added in the stopped state is visible and startable.** Honoring
  `initial_state: stopped` on the API path skipped creating its supervisor
  altogether, so the process existed only in the configuration — absent from the
  process list and impossible to start. It now gets a registered (unstarted)
  supervisor, exactly as at startup.
- **A oneshot that completed is not reported as failed.** Marking a supervisor
  with no live instances as failed also caught oneshots, for which finishing is
  success.
- **A failed update restores the previous process on its own deadline.** The
  restore reused the update's context — often the very thing that had just
  expired — so it could fail immediately and leave the service down.

- **Adding a process at runtime honors `schedule` and `initial_state`.** A
  process added through the API with a cron `schedule` was started as a
  long-running supervisor — running the job continuously instead of on its
  schedule — and one added with `initial_state: stopped` started immediately.
  Both now behave as they do at startup.
- **Removing a process also removes its scheduled job.** Deleting a scheduled
  process dropped only its config entry, leaving the cron job firing against a
  process that no longer existed.
- **A rejected process update no longer leaves the service down.** If the new
  configuration failed to start, only the config was rolled back — the old
  supervisor had already been stopped, so the process stayed down. The previous
  configuration is now restarted.
- **A container whose restored workload dies exits non-zero.** A process brought
  back from a checkpoint recorded no exit status when it died, so PID 1 could
  exit 0 after its entire workload disappeared.
- **A process whose instances have all died no longer reports itself running.**
  The supervisor kept its `running` state, so readiness and the API reported a
  dead service as healthy.

- **Stopping an instance that just exited can no longer resurrect it.** If an
  instance died on its own moments before it was stopped (a scale-down, or a
  shutdown), the stop returned early without recording that the instance must
  stay down — so its monitor could still start a replacement, which the caller
  had already dropped from the instance list, leaving a live process nothing was
  tracking. The intent is now recorded whatever state the instance is in.

- **Scaling down keeps track of an instance that would not stop.** `ScaleDown`
  truncated its instance list even when stopping had failed, so a process that
  survived the shutdown was left running with nothing tracking it — and a later
  scale-up would start a replacement on the same instance index and port,
  alongside the orphan. It now keeps the instance and reports the failure.

- **A force-kill can no longer hang PID 1.** `shutdown.kill_signal` is
  operator-configurable, so it can name a signal the process ignores (a trapped
  `SIGTERM`, or `SIGSTOP`, which never terminates). The force-kill then waited
  for the process to exit *forever*, with the manager lock held — freezing
  shutdown, reload and the API. The wait is now bounded and escalates to a real
  `SIGKILL`, which cannot be caught, blocked or ignored.
- **A supervisor that failed to stop stays authoritative for its process.**
  `Stop` cleared the instance list and marked itself stopped even when it was
  returning errors, so the manager lost track of a still-running child — and
  could then start a second copy alongside it. On failure it now keeps its
  instances and reports a failed state.
- **Webhook URLs are redacted.** `SLACK_WEBHOOK_URL`, `DISCORD_WEBHOOK_URL` and
  similar carry their secret in the URL path rather than as userinfo, so the
  credential check did not catch them.

- **A credential-bearing URL is redacted whatever its name.** The public/frontend
  exemptions were checked first, so `SITE_URL=https://user:pw@host` and
  `VITE_DATABASE_URL=postgres://user:pw@db/app` were returned in cleartext. A
  value carrying real credentials now always wins. Compact password names
  (`DBPASS`, `SMTPPASS`) are covered too.
- **Aborting a reload really leaves the stack untouched.** When a process refused
  to stop, the reload aborted after having already stopped the ones before it,
  leaving half the stack down while reporting the configuration unchanged. It now
  restores what it stopped before returning, and says so if it could not.
- **The rollback no longer orphans a process it could not stop.** It counted the
  failure but still dropped the supervisor, leaving a live process with nothing
  managing it — and then started a second copy. It now keeps the supervisor and
  skips restoring that name.

- **A "public" name no longer exempts a real secret.** The public-value
  exemption was checked first, so `RECAPTCHA_SITE_SECRET`, `SITE_PRIVATE_KEY`
  and `PUBLIC_SECRET_KEY` were returned in cleartext. An explicit secret word now
  always wins; the exemption only overrides the weak "ends in key" match.
- **A readiness-only health check no longer restarts the process.** `mode:
  readiness` is documented as gating dependents, but a failing probe still killed
  and restarted the service. It now only gates readiness; `liveness` and the
  default `both` still restart.
- **A failed restart no longer strands its dependents.** When a replacement
  instance could not be started, readiness was left re-armed but never resolved
  and the all-processes-dead sweep was not run, so dependents waited out the full
  dependency timeout and the container could idle with no workload. The failure
  now resolves readiness and triggers the sweep.
- **A dead long-running dependency is no longer reported ready.** A process with
  no health check answered "ready" immediately even when all its instances had
  exited; it now reports that readiness is impossible.
- **A reload that cannot stop a process aborts instead of duplicating it.** The
  stop failure was logged and the reload continued, replacing the supervisor
  entry — leaving the old process running with nothing managing it, alongside a
  new copy. The reload now refuses and leaves the running configuration in place.

- **Public keys are no longer masked as secrets.** `PUBLIC_KEY`,
  `STRIPE_PUBLISHABLE_KEY`, `RECAPTCHA_SITE_KEY` and frontend-exposed variables
  (`MIX_*`, `VITE_*`, `NEXT_PUBLIC_*`) are published by definition, so hiding
  them in the API only cost the operator information.

- **Erlang/RabbitMQ cluster cookies are redacted** (`RABBITMQ_ERLANG_COOKIE`),
  while ordinary cookie settings (`COOKIE_DOMAIN`, `SESSION_COOKIE_NAME`) stay
  readable.
- **A long-running process that has died stops advertising itself as ready.**
  Readiness was only re-armed when a process started or auto-restarted, so one
  that exited without a restart (`restart: never`, or an exhausted restart
  budget) kept its previous run's readiness — a dependent started later saw a
  dead service as ready. A oneshot is unaffected: for it, finishing IS the
  success condition.

- **More secret env vars are redacted.** The abbreviated forms (`DB_PASS`,
  `MYSQL_PWD`), separator-less compounds (`SECRETKEY`) and registry credentials
  (`DOCKER_AUTH_CONFIG`) were still returned in cleartext. The short forms
  require a boundary on both sides, so `COMPASS_DIR` and `PASSENGER_ROOT` stay
  readable.
- **A restarted process is no longer treated as ready from its previous run.**
  Readiness was only re-armed on an explicit start, so a dependency that became
  ready, crashed, and was auto-restarted still looked ready — a dependent started
  afterwards (by a reload or scale-up) launched against a process that was only
  just booting. Automatic restarts now re-arm it too.
- **A readiness signal from a superseded run is ignored.** A waiter that
  sampled the signals just as the process restarted could observe the retired
  run's "ready" and release its dependents against the new, unproven one.
  Signals now carry a generation, and a waiter ignores any that is not from the
  current run.
- **The reload rollback counts processes it could not stop.** Stop failures were
  logged but not counted, so a rollback could report success while a process from
  the failed configuration was still running.

- **More secrets are redacted, and a few settings are readable again.** The
  previous pass over the secret-name pattern fixed its false positives but
  introduced false negatives: `AWS_ACCESS_KEY_ID`, `PRIVATE_KEY_PEM`, WordPress's
  `*_SALT` values, separator-less names (`DBPASSWORD`) and camelCase
  (`jwtSecret`) were all returned in cleartext. Matching now requires a secret
  word to be followed by a non-letter (or end), which catches those while still
  leaving `TOKENIZER_PATH` and `SECRETARY_EMAIL` visible. Password-only URLs
  (`redis://:secret@host`, common for Redis and AMQP) are detected too.
- **Creating a process rejects the redaction placeholder.** `POST /processes`
  had no equivalent of the update path's guard, so cloning a process read from
  the API started it with `***REDACTED***` as its password — which
  `config/save` would then write to the YAML. It is now a 400.
- **The reload rollback budgets the whole rollback, waits for dependencies, and
  counts accurately.** It used a per-process timeout for the entire sequence, so
  it could report processes as down while their start was still in flight; it
  restarted processes without honoring `depends_on`, so a rolled-back stack could
  start a service before its migration finished; and its error path over-counted
  failures.
- **A waiter is no longer stranded when a process restarts underneath it.** If a
  supervisor re-armed its readiness signals while a dependent was already
  waiting, the waiter kept watching the retired channel until its timeout. It is
  now woken to watch the new run.
- **The API client escapes process names in URLs** (paths and the log-stream
  query), so a name containing a space or `&` no longer misroutes.
- **A completed oneshot releases its resource-sampling handle** instead of
  keeping a handle to a dead PID for the container's lifetime; its metrics
  history is retained.

- **Readiness is re-armed on every run.** The readiness signals were sticky for
  a supervisor's whole lifetime, so a restarted service counted as ready before
  it had proven anything, and — with readiness now also carrying a failure
  signal — a oneshot that failed once would keep failing its dependents forever,
  even after a successful re-run (both signals closed, the waiter picking between
  them at random). A new run now resets readiness, and the signals moved to their
  own mutex so a waiter cannot race the re-arm. (CONC-16 / PID1-7)

- **A failed oneshot no longer stalls startup for the dependency timeout.** With
  oneshot readiness gated on successful completion, a oneshot that *failed* never
  signalled anything, so its dependents waited out the full `dependency_timeout`
  (5 minutes by default) — with the manager's write lock held, during which PID 1
  also could not act on SIGTERM. A failed oneshot now immediately signals that
  readiness is impossible, and dependents fail in milliseconds with an error
  naming the exit code.
- **A failed reload's rollback no longer runs on a dead context.** The rollback
  reused the reload's context, but the failures that trigger a rollback (a
  dependency wait timing out, a cancelled request) are exactly the ones that
  exhaust it — so the rollback force-killed the old processes and then refused to
  start any of them, turning a failed reload into an outage while reporting
  success. It now runs on a detached, separately-bounded context, tears down in
  reverse dependency order, and reports how many processes it could not restore
  instead of always claiming a clean rollback.
- **Per-process CPU% now really is recent usage.** The previous change cached the
  gopsutil handle but still called `CPUPercent()`, which divides total CPU time
  by the process's *lifetime* — so the gauge kept reporting a historical average
  no matter how the handle was managed (measured: an idle process still reported
  72.8%). The collector now uses the interval-based reading that the cached
  handle actually enables, so an idle process reads ~0%. The first sample after a
  process starts or restarts reports 0; the scale is unchanged (100 = one core).
- **`POST /processes` returns the right status code.** It hardcoded 500, so a
  duplicate name returned 500 instead of 409 and an invalid definition 500
  instead of 400, defeating the typed errors added earlier.
- **TUI: the detail view's footer advertised a dead key.** It still said
  `<s> Stop` after Stop moved to `x`, so pressing `s` there did nothing.
- **The log-stream endpoint's 405 is JSON like every other endpoint** (it was
  `text/plain`), and the API client no longer treats an empty 2xx body as a
  decode error.
- **The OpenAPI spec's `PUT /processes/{name}` body was wrong** — it declared a
  bare process object, but the endpoint requires a `{"process": {…}}` wrapper, so
  a generated client got a 400.

- **TUI restart/stop now actually ask for confirmation, and Stop is `x`
  everywhere.** The help promised "(with confirmation)" for restart, start, and
  stop, but restart and stop fired immediately with no prompt. Worse, `s` meant
  Start in the process list but Stop in the detail view — so the same key started
  a service in one view and stopped it in another. Restart and stop now open the
  confirmation dialog in both views, Stop is bound to `x` consistently (Start
  stays `s`, and runs immediately since it is not destructive), and the help text
  matches the real behavior. (DX-4)

- **The live SSE log pipeline is now tested end to end.** `handleLogStream`,
  `SubscribeLogs`, and the log broadcaster had almost no coverage — the SSE
  endpoint had never served a request in a test. Added a test that connects to
  the stream, broadcasts a log entry through the manager, and asserts it arrives
  as an SSE data frame. (TEST-6)

- **Clearer CLI errors when the daemon is not reachable, and a `--url` alias on
  `tui`.** A control command that could not reach the API printed only a raw
  `dial tcp … connection refused`. All the client commands now share one error
  renderer that appends a hint ("The daemon may not be running. Start it with
  'cbox-init serve', or point --url …") on a connection failure. `tui` also
  accepts `--url` as an alias for `--remote`, so the endpoint flag is spelled the
  same everywhere. (DX-8)

- **The CLI control commands are now actually tested.** The `list`/`restart`/…
  subprocess tests asserted nothing (only `t.Logf`), so any regression in the
  client commands passed green. Added tests that run the CLI against an httptest
  server and assert on real output and exit codes: `list` prints the process rows
  and exits non-zero when a process is unhealthy; `restart` confirms on success
  and exits non-zero (with an error message) on a 404. (TEST-4)

- **Fixed a data race in resource sampling introduced by the CPU% handle
  cache.** Caching the gopsutil process handle (PERF-3) meant a handle could be
  read by two goroutines at once, and gopsutil's `Process` caches internal state
  and is not concurrency-safe. Each cached handle now carries a mutex that
  serializes samples taken through it (held outside the collector lock so one
  instance's sampling does not block others). Caught by the `-race` gate.

- **Per-process CPU% is now the recent usage, not a lifetime average.** The
  resource sampler created a fresh gopsutil handle every tick, and gopsutil
  computes `CPUPercent` as busy-time since the handle was created — so the
  `cbox_init_process_cpu_percent` gauge reported each process's lifetime-average
  CPU and sat nearly flat instead of tracking load. The collector now reuses the
  handle across ticks (recreating it if the instance restarts with a new PID and
  evicting it when the instance stops), so the gauge reflects usage since the
  previous sample. (PERF-3)

- **A failed reload no longer leaves services down — it rolls back.** Hot reload
  stopped the removed/changed processes and swapped the config *before* the new
  configuration was proven to start. If a new or changed process then failed to
  start (e.g. a bad command), the reload returned an error with services left
  stopped. The manager now snapshots the running configuration, and on a start
  failure tears down whatever the failed reload brought up and restores the
  previously-running processes on their old definitions (best-effort), returning
  an error that says it rolled back. (CDX-10)

- **405 responses now include an `Allow` header, and a doubled word in
  `check-config` is gone.** Every `405 Method Not Allowed` from the management
  API now advertises the accepted methods as RFC 7231 §6.5.5 requires (clients
  and proxies rely on it). And the suggestion formatter printed "→ Consider:
  Consider …" because the suggestions already begin with "Consider"; the
  redundant prefix is removed. (DX-13)

- **Stopping the management API is now bounded and never hangs.** `Server.Stop`
  called `http.Server.Shutdown(ctx)` and surfaced any error, so a lingering
  keep-alive connection made it block until the caller's deadline and then report
  "context deadline exceeded" (which also made the API stop tests flake on loaded
  CI runners). Stop now forces the connections closed if the graceful drain does
  not finish within the context, so it always returns promptly and cleanly.
  (TEST-8)

- **Startup no longer mixes log formats or claims the config is valid before it
  loads.** The permission-setup and runtime-validation phases ran before the
  logger was configured, so they logged in slog's text format while everything
  after config load was JSON — one startup, two formats. A structured logger is
  now bootstrapped from the environment (`LOG_FORMAT`/`LOG_LEVEL`, or the
  `CBOX_INIT_GLOBAL_*` overrides) before those phases, then refined from the
  config. The runtime php-fpm/nginx validation also logged a generic "All
  configurations valid", which read as if the cbox-init config had passed right
  before a "Failed to load configuration"; it now names the runtime service
  configs explicitly. (DX-9)

- **The Laravel scaffold no longer generates a queue worker that races Horizon.**
  `scaffold laravel` enabled both Horizon and a raw `queue:work --queue=default`
  worker by default. Horizon supervises its own workers for every queue, so the
  two drained the `default` queue simultaneously and raced for each job. The raw
  worker is now omitted whenever Horizon is enabled (Symfony and Horizon-less
  Laravel setups still get it). The generated API block also documents its
  loopback-by-default binding and how to secure it. (DX-11)

- **The quick-start guide now actually builds and runs.** Its Dockerfile
  `COPY nginx.conf` referenced a file the guide never created, so `docker build`
  failed on the first step, and the Nginx `/health` check pointed at a route no
  config served. The guide now includes a minimal working `nginx.conf` (health
  endpoint plus a PHP-FPM `fastcgi_pass`), points readers at `scaffold` and
  `check-config`, drops a reference to a non-existent `priority` field, and notes
  the loopback-by-default API binding. The `api_host` field comment in the config
  schema, which still described the old all-interfaces default, is corrected to
  match. (DX-12)

- **Hot reload no longer silently ignores changes to `user`, `group`, logging,
  memory limits, heartbeat, or scaled-port settings.** `Process.Equal` — which
  the config reload uses to decide whether a process needs restarting — compared
  only a subset of fields, so editing a service's `user:` (e.g. dropping it from
  root to an unprivileged account) and issuing a reload left it running under the
  old identity with no indication. `Equal` now covers every field of the process
  definition, including the full `logging`/`heartbeat` trees, and a drift-guard
  test asserts each field is compared. (CDX-9)

- **A slow service can no longer hold shutdown past the global deadline.** When
  stopping an instance, the graceful wait was bounded only by that process's own
  `shutdown.timeout`, ignoring the caller's context — so a service with, say,
  `shutdown.timeout: 300` kept PID 1 (and, under the manager lock, the API)
  waiting five minutes even when the global `shutdown_timeout` was 30s. The wait
  now also honors the context deadline the manager derives from
  `shutdown_timeout`, escalating to the kill signal as soon as either fires.
  (PID1-5)
- **A panic in the restored-process watcher no longer crashes PID 1.**
  `monitorRestored` — the goroutine that watches a warm-tier process brought back
  from a checkpoint — had no panic recovery, unlike its sibling `monitorInstance`,
  so a panic in the restart path would take down the init process. It now recovers,
  marks the instance failed, and always closes its done channel. (CONC-12)

- **The container exits non-zero when its workload dies.** When all managed
  processes were dead, PID 1 returned 0, so Docker `restart: on-failure` and
  Kubernetes saw a *successful* exit and did not restart a crash-looped
  container. cbox-init now exits non-zero when the death is abnormal — any
  process exited non-zero or was signalled, or a long-running process is dead
  even after a clean exit — while a container whose only work was a oneshot that
  completed with exit 0 still exits 0.
- **Lifecycle hooks, exec health checks, and scheduled jobs no longer lose their
  exit status to the PID-1 reaper.** As PID 1, cbox-init runs a wildcard reaper
  (`Wait4(-1)`) that races the `Wait()` of any child it spawns directly. Only
  supervised processes registered with it; hooks, exec health checks, and
  scheduled jobs called `Run()`/`CombinedOutput()` unregistered, so if the reaper
  won the race their `Wait()` returned `ECHILD` and the run was misread as a
  failure — a *successful* pre-start hook could abort container startup, and a
  *passing* exec health check could trigger a restart. All three now run through
  a shared `signals.RunSupervised` that registers the child before waiting and
  recovers the reaper-captured status (a clean exit stays a success). The common,
  non-raced path is unchanged.
- **Processes added or updated via the API are now fully validated.** Only the
  command and scale were checked, so a `POST /processes` with a typo'd restart
  policy (`on_failure`) or an invalid `type`/`initial_state` was accepted with
  201 and silently degraded — an unknown restart policy became "never", so the
  service crashed once and stayed down. The manager now applies defaults and
  validates the whole definition (rejected with 400).
- **A checkpointed process is no longer counted as dead.** The all-processes-dead
  sweep treated a warm-tier checkpointed instance as not-running, so a container
  whose workload was snapshotted could trip the "all dead → shut down" path and
  discard the checkpoint. Checkpointed instances now count as alive.
- **Fixed a data race on the process scale config.** `scaleFromZero` wrote the
  process's `Scale` without the manager lock, racing config reads and the locked
  scale updater; it now routes through the locked path.
- **API status codes are now correct and typed, not guessed from the message.**
  `httpStatusFromError` matched on message substrings, so rewording a manager
  error silently flipped a 404 to a 500, an unrelated `exec: … executable file
  not found in $PATH` was misreported as 404, and a wrong-state operation (e.g.
  starting an already-running process) returned 500 instead of a 4xx. The manager
  and scheduler now return typed sentinel errors (`ErrProcessNotFound`,
  `ErrProcessExists`, `ErrInvalidState`, `ErrInvalidArgument`, `ErrJobNotFound`),
  and the API maps them with `errors.Is` — not-found → 404, exists/wrong-state →
  409, bad-input → 400.
- **Shutdown no longer hangs behind a running scheduled job.** The manager
  waited unboundedly for the scheduler to stop while holding its write lock, and
  cron jobs ran under `context.Background()` so shutdown couldn't cancel them — a
  wedged job (a hung migration) froze shutdown and the API indefinitely. The
  scheduler now runs jobs under a lifetime context it cancels on stop, and the
  manager bounds the stop wait with the shutdown timeout.
- **Async job triggers now run to completion.** `POST /processes/{name}/schedule/trigger`
  ran the job under the HTTP request's context, which net/http cancels the moment
  the handler returns its `202` — so the job was cancelled right after being
  accepted. The async trigger now detaches from the request's cancellation.
- **Resource-metrics history is no longer O(n²) to read.** `TimeSeriesBuffer.GetRange`
  prepended each sample to a growing slice, reallocating and copying the whole
  result every iteration (~260k element copies for a full 720-sample read). It now
  appends newest-first and reverses once.
- **Fixed a data race in the API rate limiter.** A visitor's `lastSeen` was
  written on every request without the limiter lock while the cleanup goroutine
  read it under the lock. It is now an atomic value.
- **The API route table is defined once.** `Start` and `StartSocketOnly` each
  hand-maintained an identical list of routes differing only by the auth flag, so
  a new endpoint added to one and forgotten in the other would silently 404 in
  that mode. Both now build their mux from a single `buildMux` helper.
- **Misspelled config keys are now rejected instead of silently ignored.** A
  mistyped `health_chek:` used to turn off health checking with no warning, and a
  fabricated key like `scale_locked:` did nothing. Config loading now rejects any
  key that is not a real field, reporting the offending key with the file's own
  line number. (This surfaced a dead `scale_locked` key in the development
  example, now removed.)
- **`check-config` reports the same error every run.** The fail-fast validator
  iterated processes in map order, so a config with several problems surfaced a
  different error each run — whack-a-mole to fix and non-deterministic in CI. It
  now iterates in name order.

- **Health checks no longer kill-loop a slow-starting service.** After a
  health-triggered restart, the monitor kept its accumulated failure count and
  gave the replacement no warmup grace, so a service that took longer than one
  probe period to boot was killed on the very next check and abandoned once its
  restarts ran out. The monitor is now re-armed on each health restart — failure
  history reset and a fresh `initial_delay` grace window applied — so the
  replacement is judged from a clean slate.
- **The health-check monitor no longer leaks a goroutine on stop.** Its status
  sends were not guarded by the context, so if the consumer had already exited
  with a status buffered, the monitor blocked forever on the capacity-1 channel,
  leaking the goroutine and its ticker on every supervisor stop. The sends now
  select on the context.
- **Editing one process no longer restarts the whole stack.** `UpdateProcess`
  already stops and restarts the edited process with its new config, then
  additionally called an internal `restartAllProcesses` that bounced *every*
  running process (nginx, php-fpm, every sibling) in map order, ignoring the
  dependency DAG and restarting the just-edited process a second time. The
  redundant call is gone; a one-process edit now touches only that process.
- **Processes added or updated at runtime are now wired for death detection.**
  Supervisors created by `AddProcess`/`UpdateProcess` skipped
  `SetDeathNotifier`, so if such a process crashed with its restarts exhausted,
  the manager's "all processes dead → shut down" detection never heard about it
  and the container ran on as an empty shell. All four supervisor-construction
  sites now go through one helper, so the wiring can't drift.
- **Concurrent starts no longer multiply instances.** The manager checked a
  process's state before starting it, but outside any lock, so two callers
  (API + TUI + watcher) could both pass the check and each start `Scale`
  instances. `Supervisor.Start` is now idempotent for an already-running
  supervisor.
- **The log writer is now thread-safe, and partial lines are assembled
  correctly.** `ProcessWriter.Write` mutated an unsynchronized buffer, so the
  scheduled-job path — which hands the *same* writer to both `cmd.Stdout` and
  `cmd.Stderr`, which os/exec then drives with two concurrent copier goroutines —
  raced on it and could panic (fatal in PID 1). A mutex now guards the buffer and
  multiline state. Separately, `Write` used a `bufio.Scanner`, which emits the
  final token even without a trailing newline: a line flushed mid-write was split
  into several log entries, and the incomplete-line / oversized-buffer handling
  was unreachable dead code. `Write` now consumes only through the last newline
  and holds the trailing partial line until the next write or `Flush`.
- **A single log request could crash PID 1.** `GET /api/v1/logs?limit=N` and the
  per-process logs endpoint pre-allocated `len(processes) * limit` entries with
  no upper bound, so a large `limit` requested a multi-GB backing array (or
  overflowed to a negative capacity) — a runtime-fatal `make()` in PID 1,
  reachable on the unauthenticated local socket. The limit is now clamped to
  10000 (matching the metrics-history endpoint) and the manager caps its
  pre-allocation hint independently.

- **`shutdown.kill_signal` is now honored, and signal names are validated.**
  The per-process `shutdown.kill_signal` was defaulted to `SIGKILL` but read
  nowhere — `stopInstance` hard-coded `SIGKILL`, so a configured value did
  nothing. It is now used to force-kill an instance that overruns its graceful
  timeout. `parseSignal` recognized only four names and silently coerced
  everything else (including a valid `SIGUSR2`) to `SIGTERM`; it now understands
  the full set of forwardable/stop signals in both `SIGTERM` and bare `TERM`
  spellings, and `check-config` rejects an unknown `shutdown.signal` /
  `shutdown.kill_signal` instead of letting it silently degrade.
- **`check-config --json` now emits real JSON.** The flag advertised for CI/CD
  hand-rolled its serialization and printed Go syntax instead — a `[{ … map[errors:0 …] }]`
  dump that no `jq` pipeline or JSON parser could read, and the error path
  interpolated unescaped error text so a multi-line YAML error produced broken
  JSON too. Output now goes through `json.MarshalIndent`, round-trips through any
  JSON parser, and load/validation failures print a properly-escaped
  `{"error":"…"}`. The documented schema in `configuration/validation.md` was
  fictional (`valid`/`recommendation`/`counts`); it now matches the real output.
- **Graceful shutdown now actually happens.** Every managed process is launched
  with `exec.CommandContext`, and `Supervisor.Stop` cancelled that context
  *before* running the pre-stop hook and sending the configured shutdown signal.
  Go's os/exec watchdog SIGKILLs a child the instant its context is cancelled, so
  on every stop path — `docker stop`, `cbox-init stop`/`restart`, hot-reload,
  scale-to-zero — the child was force-killed before it ever saw SIGTERM. The
  configured `shutdown.signal`, pre-stop hooks, graceful timeout, and SIGKILL
  escalation were all dead code; PHP-FPM and nginx lost in-flight requests on
  every deploy. Context cancellation no longer kills children (`cmd.Cancel` is a
  no-op); `stopInstance` is the sole stop authority (pre-stop hook → configured
  signal → timeout → SIGKILL), and aborted-start cleanup force-kills survivors
  explicitly. Regression tests now assert a child actually *receives* SIGTERM and
  that a child ignoring it is force-killed after the timeout — the assertion no
  test made before, which is why this survived.

- **Documentation described several subsystems that do not exist.** Removed or
  corrected against the actual Go source (reviewer notes DOC-1/DOC-2, P0):
  - **Heartbeat monitoring** was documented as a full feature
    (`url`/`success_url`/`failure_url`/`method`/`headers`/`retry_count`, plus
    `cbox_init_heartbeat_*` metrics). None of it exists: `HeartbeatConfig`
    (`internal/config/types.go`) has only `enabled`/`interval`/`grace` and is
    read by no runtime code. The page is now an honest "planned / not yet
    implemented" stub, and the dead `heartbeat:` blocks were stripped from
    `configs/examples/scheduled-tasks.yaml`, `laravel-full.yaml`,
    `tui-test.yaml`, and the docs.
  - **Fabricated scheduled-task Prometheus metrics**
    (`cbox_init_scheduled_task_last_run_timestamp`/`next_run_timestamp`/
    `last_exit_code`/`duration_seconds`/`total`) and the alert rules built on
    them were removed — `internal/schedule` exports no metrics. The scheduler
    docs now point at the real status API
    (`GET /api/v1/processes/{name}/schedule` and `.../schedule/history`).
  - **Playwright / "Cbox Init Web UI" test suite** (`docs/development/testing.md`
    described 35 Playwright tests, a `web/` directory, WCAG 2.1, "100%
    coverage"). None of it exists; the page now documents the real Go test
    story (`make test`, race + coverage, Docker integration suite).
- **Documented configuration schemas did not match the code:**
  - Health-check docs used `interval`, `retries`, `expected_body`, and
    `address` for HTTP. The real `HealthCheck` struct uses `period` (10),
    `failure_threshold` (3), `initial_delay` (5), `url` for HTTP, and
    `mode: liveness|readiness|both`; there is no body matching. Fixed across
    the health-check, processes, container-readiness, scaffolding, dev-mode,
    validation, and feature-index docs.
  - The health metric was documented as `cbox_init_process_health_status`; the
    real name is `cbox_init_health_check_status{name,type}`
    (`internal/metrics/collector.go`).
  - Advanced-logging docs described a flat global schema
    (`log_multiline_enabled`, `log_redaction_patterns`, `log_filter_*`) that
    does not exist. Rewrote around the real per-process `logging:` block
    (`multiline` / `redaction` as `{name,pattern,replacement}` rules /
    `filters` / `min_level`), and dropped the GDPR/PCI/HIPAA compliance
    claims (redaction is a best-effort feature, not a certification).
- 26 files were not gofmt-clean; CI had no formatting gate to notice.
- `handleExecutionError` used a type assertion on the error, and two comparisons
  used `==`/`!=`, all of which stop matching once an error is wrapped.
- Stale PHPeek branding in the TUI header and keyboard-shortcut screen, the
  audit log's start and shutdown records, the build-info metric's help text and
  a configuration warning.

### Security

- **A publicly-bound API is no longer accepted with an ACL that restricts
  nothing.** The exposure check treated any enabled `api_acl` as sufficient, so
  `api_host: 0.0.0.0` with no `api_auth` and a **deny-mode** ACL — which permits
  everyone except the listed addresses — passed validation and served the full
  control plane to the world. Only a bearer token, or an `allow`-mode ACL with a
  non-empty `allow_list`, now counts; the error names which of the two is missing.

- **The process-detail API no longer leaks — or destroys — secrets.** Two
  problems with the env redaction: (1) a client that read a process (secrets
  masked), changed one field and PUT the whole config back wrote the literal
  `***REDACTED***` over the real secret and restarted the service with a broken
  environment — the TUI's edit flow did exactly this; the API now treats the
  placeholder as "keep the configured value". (2) The secret-name pattern both
  over- and under-matched: it masked ordinary settings (`AUTH_DRIVER`,
  `OAUTH_ENABLED`, `TOKENIZER_PATH`) while missing the ones that matter most for
  the frameworks this targets — Laravel's `APP_KEY`, and credential-bearing
  `DATABASE_URL`/`MAIL_DSN` values. Generic words now need word boundaries, the
  ambiguous ones (`auth`, `key`, `pat`) only count at the end of a name, and
  URL/DSN variables are masked when their value actually carries credentials.

- **The process-detail API redacts secret-looking environment variables.**
  `GET /api/v1/processes/{name}` returned the process's full `env` in cleartext,
  so an authenticated operator (or anything with API access) saw values like
  `DB_PASSWORD`, `API_TOKEN`, or `AWS_SECRET_KEY`. Values whose variable name
  matches a secret pattern (password/secret/token/credential/api-key/access-key/
  private-key/auth) are now masked as `***REDACTED***` in the response;
  non-secret vars and the running configuration are unaffected. (SEC-4)

- **`trust_proxy` no longer lets any client spoof its source IP.** With
  `api_acl.trust_proxy` enabled, the `X-Forwarded-For` header was trusted from
  *any* direct connection, so a client bypassing the proxy could send
  `X-Forwarded-For: <allowed-ip>` and defeat the IP ACL. A new
  `api_acl.trusted_proxies` list names the reverse proxies whose header is
  honored; `X-Forwarded-For` is now used only when the direct peer is one of
  them, and is ignored otherwise (fail closed, including when the list is empty).
  `check-config` warns when `trust_proxy` is set without `trusted_proxies`. (CDX-7)

- **TLS `min_version` is now floored at 1.2.** A configured `min_version` of
  `"TLS 1.0"` or `"TLS 1.1"` was honored verbatim, silently serving the
  management API over protocol versions deprecated by RFC 8996 and vulnerable to
  known downgrade/padding attacks. Those values are now clamped up to TLS 1.2 and
  the operator is warned once at startup that the weaker floor did not take
  effect. Defaults and `"TLS 1.3"` are unchanged. (SEC-6)
- **`config/save` refuses to write a config derived from the environment.** The
  in-memory config holds `${VAR}` placeholders already resolved to their (often
  secret) values, plus any `CBOX_INIT_*` overrides that live only in the process
  environment. Saving it — via the API `POST /config/save` or the TUI — wrote
  those secrets to disk in cleartext and destroyed the templates. `SaveConfig`
  now detects both cases and refuses with an explanatory error, pointing the
  operator at the file instead. Configs with no templating or overrides save as
  before. (SEC-2)

- **The local management socket is now owner-only (`0600`).** It was `0660`, so
  any process in the socket's group could drive the full, unauthenticated
  control plane (add/stop processes, save/reload config). It is an admin channel
  and is now restricted to its owner.
- **The management API and process credentials now fail closed.** Two paths
  failed *open* — proceeding in a less-secure state after a configuration error:
  - An **invalid but enabled ACL** (e.g. a malformed CIDR) logged the error and
    then served the endpoint with **no ACL at all** — exposing exactly what the
    operator was trying to lock down. The server now refuses to start.
  - A **user/group that could not be resolved** (a typo in `user:`) logged the
    error and ran the process as PID 1's uid — i.e. **as root**. The process now
    refuses to start instead of silently dropping the privilege drop.

## [2.5.1] - 2026-08-11

### Fixed

- **Stopping a process that has already exited is no longer reported as a failure.**
  The signal races the child's own exit: on a loaded machine the process can go
  between the liveness check and the kill, `Process.Signal` returns
  `os.ErrProcessDone`, and the stop came back "failed to send signal". `scale 0`
  then reported an error for work that was already done. `os.ErrProcessDone` and
  `ESRCH` now mean what they say; `EPERM` still fails.
- **Dependencies swept to current** — gopsutil 4.26.7, client_golang 1.24.1,
  fsnotify 1.10.1, cobra 1.10.2, otel 1.45.0, bubbles 1.0.0, alpine 3.24, and
  every GitHub Action to its current major.
- **CI could not have caught either.** `syscall.Getsid` does not exist on Linux,
  so the test build failed on the only platform this ships on, and
  golangci-lint-action v6 refuses a v2 golangci-lint, so the lint job never ran.

## [2.5.0] - 2026-08-11

### Added

- **Snapshot: checkpoint and restore a running container's processes.** A coordinator
  quiesces supervised children, owns their stdio across the checkpoint so a restored
  process keeps writing to the same pipes, and treats a checkpointed exit as a
  checkpoint rather than a crash — no restart storm on resume. The warm tier survives
  repeated cycles and recovers from an interrupted one.
- **Engine-aware autotuning for Percona and Valkey.** Sizing is derived from the
  container's real memory and CPU limits and applied at startup, including InnoDB's
  buffer-pool rounding, which previously made the applied value disagree with the
  computed one.

### Fixed

- **Every Cbox base image shipped a binary with a CRITICAL CVE.** `cbox-init` linked
  grpc v1.75.0 (CVE-2026-33186, improper HTTP/2 handling; plus GHSA-hrxh-6v49-42gf)
  and was built with Go 1.24, whose stdlib carries eight more across `net/url`,
  `crypto/x509`, `crypto/tls` and `net/http`. Trivy had been reporting this on every
  image build, but the scan runs after the push, so it never stopped a publish.
  grpc 1.83.0, `x/net` 0.57.0, `x/text` 0.40.0, and the toolchain moves to Go 1.26 in
  go.mod, both workflows and the Dockerfile.
- **Go MPTCP is disabled so the process is checkpointable.** CRIU cannot parasite-inject
  through the MPTCP sockets Go dials by default, which made scale-to-zero
  suspend/resume fail on any container running cbox-init as PID 1.

## [2.4.1] - 2026-07-15

### Fixed
- Documentation restructured for findability and dead links fixed, including the PHP-FPM auto-tuning guide, which is now reachable from the environment-variables reference.

## [2.4.0] - 2026-07-10

### Fixed

- **PID-1 zombie reaper no longer races with the supervisor's own `Wait()`.** The wildcard
  reaper (`Wait4(-1)`) could reap a supervised child before its `cmd.Wait()` ran, leaving a nil
  `ProcessState` that panicked `monitorInstance` and left the process permanently in `failed`
  (never restarted, `/readyz` stale). Supervisors now register their PIDs; a racing reaper stashes
  the exit status for the supervisor to recover, so exit codes are preserved and restarts always run.
- **Restart budget is now a sliding window, not a lifetime total.** `restartCount` accumulated for
  the life of the container, so a service that crashed more than `max_restart_attempts` times — even
  with days of healthy uptime between crashes — was abandoned forever. A new
  `global.restart_stability_window` (default `60s`) resets the budget once an instance stays up long
  enough to be considered recovered (systemd `StartLimitIntervalSec` semantics; negative disables).
- **Log tailer no longer leaks a file descriptor on every rotation.** A `defer file.Close()` inside
  the reopen path accumulated one open FD per rotation, eventually exhausting `RLIMIT_NOFILE` on
  high-rotation logs.
- **Shutdown no longer skips processes when the dependency graph is invalid.** If a reload swapped in
  a config whose dependencies no longer resolve, `getShutdownOrder` returned an empty list and left
  children to be SIGKILLed by the runtime; it now falls back to stopping all known processes.

### Security

- **Rate limiter can no longer be bypassed via `X-Forwarded-For` spoofing.** It now keys on the
  real client IP (RemoteAddr), only honoring `X-Forwarded-For` when `trust_proxy` is enabled —
  previously a client could send a unique header per request to mint a fresh token bucket and defeat
  rate limiting (and brute-force the API token).
- Config files are now written `0600` (was `0644`). A saved config can contain the management-API
  bearer token (`api_auth`), so it must not be world-readable by other UIDs in the container.
- Recursive ownership fixes use `Lchown` instead of `Chown`, so a symlink planted in a user-writable
  mounted volume (storage/, wp-content/) can't redirect the chown at an arbitrary target file.

### Added

- **`api_host` / `metrics_host`** settings to restrict the API and metrics listeners to a specific
  interface (e.g. `127.0.0.1`). Default is unchanged (all interfaces), so this is opt-in hardening.

### Fixed (reload)

- **Config reload now validates the new config before stopping anything.** An invalid config (bad
  settings or a dependency cycle) previously stopped the removed/changed services first and only then
  failed, leaving them down. A failed reload is now a no-op — the running configuration is untouched.

### Changed

- Local `make build` now derives the version from `git describe` instead of a hardcoded `1.0.0`, so
  locally built binaries report the real version. `make dev` runs against `configs/examples/minimal.yaml`.
- Added `.golangci.yml` (v2), pinned `golangci-lint` in CI, `SECURITY.md`, `CONTRIBUTING.md`, and
  Dependabot for Go modules, GitHub Actions, and Docker.

## [2.3.1] - 2026-07-08

### Fixed

- **Supervised-process stdout/stderr now actually reaches container stdout.** Info-level output
  from tracked processes (php-fpm, nginx, queue workers, and JSON- or file-tailed lines detected
  as info) was routed through `slog.Debug()` in the process-log pipeline and therefore silently
  dropped by the default `log_level: info` handler — only `warn`/`error` survived. The result: a
  container's normal application logs never appeared in `kubectl logs` / `docker logs`, and a
  Laravel error logged via `LOG_CHANNEL=stderr` was invisible. Info-level process entries are now
  emitted at info, restoring the documented default that `logging.stdout` / `logging.stderr`
  forward process output. (The `default` switch arm was likewise corrected from debug to info.)

## [2.3.0] - 2026-07-07

### Added

- **Active HTTP readiness/liveness endpoints** — set `global.readiness.http_port` to expose:
  - `GET /readyz` → `200` when all tracked processes are ready, `503` otherwise (JSON body lists
    each tracked process's state). Drives the Kubernetes `readinessProbe`.
  - `GET /livez` → `200` whenever cbox-init can answer. Drives the `livenessProbe`.

  Unlike the readiness **file** (passive, can go stale if the supervisor wedges), these are served
  by cbox-init itself: a hung supervisor stops answering and the probe fails. The file remains for
  `exec` probes — the two are complementary. Bound to `0.0.0.0` by default so the kubelet can reach it.

## [2.2.0] - 2026-07-07

### Added

- **Startup performance controls** — new options to tune process manager startup behavior.

### Changed

- **Dependency-aware reload** — configuration reloads now respect process dependency ordering.
- **Secure runtime observability defaults** — metrics/observability endpoints now ship with safer, locked-down defaults.

### Fixed

- **`version` reported the wrong number on every release** — the version was a `const`, which the `-ldflags "-X main.version=..."` linker flag cannot override, so all builds reported `1.0.0`. It is now a `var` (default `dev`); release builds report the injected semver.
- **Health readiness semantics** — a process is now only reported ready when it is genuinely ready (fixes false-healthy reporting).
- **Hardened process lifecycle handling** — more robust start/stop/restart and supervisor edge-case handling.

## [2.1.1] - 2026-05-07

### Fixed

- **Permission setup: respect PUID/PGID and auto-detect www-data uid** — Framework directory ownership (`storage/`, `var/`, `wp-content/`) previously hardcoded uid/gid 82 (Alpine convention), which silently broke on Debian-based images where `www-data` is uid 33. The binary now resolves the app user via: (1) `PUID`/`PGID` env vars, (2) `/etc/passwd` lookup of `www-data`, (3) fallback to 82/82. This fixes Laravel 500 errors caused by view cache write failures on `php-fpm-nginx:*-bookworm` images.

## [2.1.0] - 2026-05-07

### Added

- CLI commands for process control (`list`, `status`, `start`, `stop`, `restart`, `scale`, `reload-config`, `logs`)
- Always-on Unix socket for CLI-to-daemon communication
- Log file tailing with rotation support
- API client package (`internal/apiclient`) extracted from TUI
- Log subscriber system for real-time log streaming

## [2.0.1] - 2026-04-17

### Fixed

- Oneshot processes now default to `restart: never` instead of inheriting the global restart policy

## [2.0.0] - 2026-04-17

### Changed

- Rebranded from phpeek-pm to cbox-init

## [1.2.2]

### Added

- Scaffolding `--observability` flag and streamlined presets
