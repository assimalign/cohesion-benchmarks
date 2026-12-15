# Benchmark conventions

How benchmarks are laid out, written, run and tracked in this repository. The repository mirrors
[cohesion](https://github.com/assimalign/cohesion)'s high-level areas, not its project design.

## Layout

```
cohesion-benchmarks/
├── Directory.Build.props / .targets      repository defaults; package versions (one place)
├── global.json                           SDK pin (matches cohesion)
├── Assimalign.Cohesion.Benchmarks.slnx   every project
├── harness/
│   └── Assimalign.Cohesion.Benchmarks.Harness/src     entry point, run profiles, out-of-process toolkit
├── benchmarks/
│   ├── libraries/<Area>/                 one folder per cohesion libraries/<Area>
│   │   └── benchmarks/
│   │       └── Assimalign.Cohesion.<Area>.Benchmarks/src/
│   │           ├── Program.cs
│   │           └── <Package>/<Subject>Benchmarks.cs   one folder per cohesion package under test
│   └── resources/<Area>/                 one folder per cohesion resources/<Area>
│       ├── benchmarks/
│       │   ├── Assimalign.Cohesion.<Area>.Benchmarks/src/   the area's BenchmarkDotNet suite
│       │   └── Assimalign.Cohesion.<Area>.Benchmarks.<Role>/src/   end-to-end harness parts (servers, runners)
│       ├── targets/catalog.json          external applications the area compares against (optional)
│       └── README.md
├── scripts/                              Invoke-Benchmarks, Compare-Benchmarks, ConvertTo-BenchmarkHistory
└── .github/workflows/
    ├── benchmarks.yml                    CI: validation on pull requests, history and regression alerts on main
    └── cohesion-pin.yml                  daily pull request that moves the pinned cohesion build
```

- **One BenchmarkDotNet suite per area**, named `Assimalign.Cohesion.<Area>.Benchmarks`. Inside it, one folder per
  cohesion package under test, named after the package without the `Assimalign.Cohesion.` prefix
  (`Http.Connections/`, `Http.Cookies/`; the area's root package gets the area name: `ObjectPool/`).
- **Project names are unique across the repository** (BenchmarkDotNet locates the project by name).
- **`*.Benchmarks` is the marker.** A project whose name ends in `.Benchmarks` becomes an executable that references
  BenchmarkDotNet and the harness automatically (`Directory.Build.props`). Anything else (an end-to-end server, a
  load runner) is an ordinary project and is not run by `Invoke-Benchmarks` or CI's history job.
- An area with nothing to measure yet (`App` packages frameworks; `OpenTelemetry` is a placeholder) keeps a
  `README.md` saying so, so the gap is visible.

## Referencing Cohesion

Suites measure the **packages cohesion's CI publishes** to the Assimalign GitHub Packages feed, never a source
checkout. cohesion's `ci-packages.yml` publishes the full release set for every `main` push
(`11.0.0-preview.0.ci.<run>`) and every same-repository pull request commit (`11.0.0-preview.0.pr.<pr>.<run>`). A
suite names the packages it measures; they resolve at one version for the whole repository:

```xml
<CohesionReference Include="Assimalign.Cohesion.Http.Connections" />
<CohesionReference Include="Assimalign.Cohesion.Web.Authentication.Bearer" />
```

- **The pin.** `CohesionPackageVersion` in `Directory.Build.props` is the build every local run and every pull
  request check uses; the Web harness's `global.json` pins its Cohesion SDKs to the same build.
  `./scripts/Update-CohesionVersion.ps1` moves both to the newest `main` build (or `-Version <v>`). cohesion keeps
  only the newest 20 `main` builds, so a pin older than that stops restoring; move it at least that often.
  `.github/workflows/cohesion-pin.yml` runs the script daily and, when the pin moved, opens or updates one
  `chore: pin cohesion <version>` pull request from the `chore/cohesion-pin` branch; merging it moves the pin. Its
  header lists the token it needs for that pull request to get the `benchmarks` check.
- **Another build.** `-p:CohesionPackageVersion=<v>` (or `Invoke-Benchmarks.ps1 -CohesionVersion <v>`) measures any
  build still on the feed. `./scripts/Resolve-CohesionVersion.ps1` finds one: the newest `main` build by default,
  `-PullRequest <n>` for a cohesion pull request's newest build (an unmerged change: no checkout, no local pack; a
  pull request's builds are deleted when it closes), `-Version <v>` for the commit behind a version. It reads
  cohesion's public workflow history through the GitHub CLI.
- **Credentials.** GitHub Packages needs a token with `read:packages` even to read. `nuget.config` holds no
  credential; supply one through the environment, keyed by the source name:

  ```powershell
  gh auth refresh -h github.com -s read:packages      # once
  $env:NuGetPackageSourceCredentials_assimalign = "Username=<github-user>;Password=$(gh auth token)"
  ```

  CI uses the workflow token, or the `COHESION_PACKAGES_TOKEN` secret when one is set.
- Source-only test helpers (cohesion's test doubles, its test corpora) are not in the packages. A suite that needs
  one carries its own copy (`Web.Benchmarks/src/Fixtures/BenchmarkHttpContext.cs`; the OpenAPI corpus, with its
  `NOTICE.md`).

Suites run **in-process** (BenchmarkDotNet's `InProcessEmitToolchain`): the measured code is what you built, with
no rebuild of every suite in a generated child project, which keeps CI short. `--out-of-process` opts back into
BenchmarkDotNet's default toolchain (for example to compare GC modes in separate processes) and forwards
`CohesionPackageVersion` to the child build.

Comparison packages (the non-Cohesion counterpart) are referenced without a version; the version lives in
`Directory.Build.targets`.

End-to-end harnesses that run a real Cohesion application (the Web harness) use the Cohesion SDKs from the same feed,
pinned in their `global.json`; see their README.

## Writing a benchmark

```csharp
// Program.cs — the same in every suite
public static class Program
{
    public static int Main(string[] args) => BenchmarkProgram.Run(args, typeof(Program).Assembly);
}
```

- **Compare against the counterpart when there is one**, and make the counterpart the `Baseline`, so `Ratio` reads
  "Cohesion relative to the counterpart" (below 1 is better). Name the counterpart's method after it:
  `Parse` (Cohesion) and `Parse_SystemTextJson` (baseline). A class that compares several operations uses
  `[GroupBenchmarksBy(BenchmarkLogicalGroupRule.ByCategory)]` with one `[BenchmarkCategory]` per operation.
- **No per-class jobs or exporters.** The profile decides the job; the harness adds the memory diagnoser, the GitHub
  markdown table and the full JSON report. Use job-mutator attributes (`[ExternalWorkload]`, `[InvocationCount]`)
  only when the workload needs them.
- **Stable names.** CI keys history on `Namespace.Class.Method(Params)`. Renaming a benchmark starts a new series;
  do it deliberately.
- **Keep setup out of the measurement**: build inputs in `[GlobalSetup]`, return results so the JIT cannot discard
  the work, and keep `[Params]` small (each combination is a CI series).
- **Measure what a request or caller pays.** Prefer the public API a consumer calls. Reach internals only when the
  question is about the internal itself, and say why in the class comment.

## Out-of-process targets

Not everything worth comparing is .NET code in the benchmark process: a Node or Go server, nginx in a container, a
database engine, a published Cohesion application, a CLI. An area lists those in `targets/catalog.json` (same
field names as the database suite's engine catalog):

```json
{
  "schemaVersion": 1,
  "targets": [
    { "id": "node", "kind": "process", "command": "node",
      "arguments": ["{catalogDir}/node-http/server.js", "{port}"],
      "ports": [{ "published": 0 }], "requires": ["node"],
      "readiness": { "kind": "http", "path": "/" }, "endpointTemplate": "http://{host}:{port}/" },
    { "id": "nginx", "kind": "container", "image": "docker.io/library/nginx:1.27-alpine",
      "ports": [{ "internal": 80, "published": 0 }],
      "readiness": { "kind": "http", "path": "/" }, "endpointTemplate": "http://{host}:{port}/" }
  ]
}
```

- `kind`: `process` (a long-running server started by the harness), `container` (docker or podman, whichever is
  running), or `command` (runs to completion; one run is the measured operation).
- `readiness`: `tcp` (default when there is a port), `http` (any status below 500), `log` (a regex on its output),
  `exec` (a command that exits 0), `none`.
- Placeholders: `{host}`, `{port}`, `{port:N}`, `{repoRoot}`, `{cohesionVersion}` (the measured cohesion package version),
  `{catalogDir}`, `{exe}`.
- `requires` (executables that must run, probed with `--version` or the given arguments) and `requiresFiles` (for
  example a published server) let a run skip a target this machine cannot start instead of failing.
  `COHESION_BENCHMARK_TARGETS=node,cohesion` restricts a run to those ids.

Benchmarks select targets with `[ParamsSource]` and start them in `[GlobalSetup]`:

```csharp
public IEnumerable<string> Targets => Catalog.AvailableIds(ExternalTargetKind.Process);

[ParamsSource(nameof(Targets))]
public string Target { get; set; } = "";

[GlobalSetup]  public void Start() => _target = Catalog.Start(Target);
[GlobalCleanup] public void Stop() => _target.Dispose();
[Benchmark]    public Task<int> Get() => /* one request to _target.Endpoint */;
```

Macro-sized work (starting a server, running a command) goes in a class marked `[ExternalWorkload]`, which switches
the profile's job to BenchmarkDotNet's monitoring strategy (no pilot, one invocation per iteration). BenchmarkDotNet
measures latency per operation; throughput under concurrent load belongs in an end-to-end harness (see the Web
area's runner).

## Running

```powershell
./scripts/Invoke-Benchmarks.ps1 -Area ObjectPool                         # one area, local profile
./scripts/Invoke-Benchmarks.ps1 -Scope libraries -Profile dry             # does everything build and run?
./scripts/Invoke-Benchmarks.ps1 -Area Http -Filter '*Cookie*' -CohesionVersion 11.0.0-preview.0.pr.1663.37
dotnet run -c Release --project benchmarks/libraries/ObjectPool/benchmarks/Assimalign.Cohesion.ObjectPool.Benchmarks/src -- --list flat
```

Profiles (`--profile`, `-Profile`, or `COHESION_BENCHMARK_PROFILE`): `local` (BenchmarkDotNet's default job, for
investigations), `ci` (1 launch, 5 warmups, 20 iterations: bounded and comparable run to run), `dry` (one
invocation: proves it runs). Results land in `.artifacts/results/<suite>/` (git-ignored).

Result folders and exported measurements are not committed. The nightly workflow uploads raw
results as run artifacts and publishes time/allocation history to `gh-pages`; use those artifacts
and the dashboard for measurements. Local `results/` folders are also git-ignored.

## Legs: operating system, framework and runtime

A **leg** is one combination of operating system, target framework and runtime that the suites are measured on.
The profile decides how hard a benchmark is measured; the leg decides what it is measured on.

| Axis | Values | Where it comes from |
| --- | --- | --- |
| OS | `linux`, `windows` | the workflow matrix; Linux alone on a pull request |
| Framework | `net11.0` | `BenchmarkTargetFrameworks` in `Directory.Build.props` |
| Runtime | `jit`, `aot` | `-Runtime` / `--runtime` / `COHESION_BENCHMARK_RUNTIME` |

```powershell
./scripts/Invoke-Benchmarks.ps1 -Area Http -Profile ci -Runtime aot      # the NativeAOT cases only
./scripts/Invoke-Benchmarks.ps1 -Area Http -Tfm net11.0                  # an explicit framework
```

- **Windows runs on main, on the weekly run, and on a manual run with `all-os`.** Pull requests and other
  pushes measure Linux only: the organization's plan runs at most 20 jobs at once, and a full matrix is about
  eighty legs.
- **macOS is no longer measured** (2026-12-14). No self-hosted machine can run it, and the hosted image's numbers
  moved too much from run to run to compare. The `macos` series already recorded stay on `gh-pages`, and the
  dashboard still labels them.
- **Only the frameworks cohesion ships can be measured.** Every Cohesion package targets `net11.0` and nothing
  else today, so there is one framework leg. When cohesion multi-targets, add the moniker to
  `BenchmarkTargetFrameworks` and the matrix produces a leg per entry — no project edit, no workflow edit.
- **NativeAOT is opt-in per benchmark.** The JIT leg measures the whole suite in-process after the regular
  build. BenchmarkDotNet publishes one native executable per suite and runs each class's cases in child
  processes. A case joins the AOT leg by carrying
  `[BenchmarkCategory(global::Assimalign.Cohesion.Benchmarks.BenchmarkRuntimes.Category)]`, and the workflow
  finds the areas that have one by scanning for it. Mark a case when "is this different once the JIT is gone" is
  a real question for it — reflection-free composition, generic dispatch, devirtualization-sensitive paths — and
  not otherwise. A suite with no marked case measures nothing on the AOT leg and still succeeds. AOT runs on
  Linux only. The leg trims, so two things a JIT run never shows bite here: a counterpart that cannot run natively
  compiled (AutoMapper) keeps its cases out with `[global::Assimalign.Cohesion.Benchmarks.JitOnly]`, and setup
  skips building it when `RuntimeFeature.IsDynamicCodeSupported` is false; and a reflection API (either
  configuration binder) only reaches the members the build kept, so keep the types it walks with
  `[DynamicDependency]`, the way an AOT application has to.

**Each leg is its own history series, and the baseline leg is unlabelled.** Linux + the first framework + the JIT
records under the bare area name, exactly as it always has; every other leg appends its label, so
`libraries/Http (windows) - time` and `libraries/Http (aot) - allocations` sit alongside rather than inside the
Linux series. Mixing machines into one series would make every point a comparison between runners instead of
between commits. **Numbers are therefore not comparable across legs** — compare each leg against its own history.

On 2026-12-13, the unlabelled baseline series crossed from .NET 10 to .NET 11. The cohesion pin moved from
`10.0.0-preview.0.ci.185` to `11.0.0-preview.0.ci.434`, and BenchmarkDotNet moved from `0.15.8` to
`0.16.0-preview.2`. A step at that date reflects the runtime and BenchmarkDotNet upgrades.

To compare two cohesion builds (here `main` against a cohesion pull request) or two runs:

```powershell
$main = (./scripts/Resolve-CohesionVersion.ps1).Version
$change = (./scripts/Resolve-CohesionVersion.ps1 -PullRequest 1700).Version
./scripts/Invoke-Benchmarks.ps1 -Area Http -Profile ci -CohesionVersion $main -Output .artifacts\ab\before
./scripts/Invoke-Benchmarks.ps1 -Area Http -Profile ci -CohesionVersion $change -Output .artifacts\ab\after
./scripts/Compare-Benchmarks.ps1 -Baseline .artifacts\ab\before -Current .artifacts\ab\after
```

## CI, history and regressions

`.github/workflows/benchmarks.yml`:

- **Pull requests** in this repository run every suite under the `dry` profile against the pinned build: a
  benchmark that no longer builds or throws fails the check. No numbers are recorded.
- **Weekly, on demand, and on `repository_dispatch` from cohesion** (`cohesion-main`, optional
  `client_payload.version`) the `ci` profile runs every suite against the newest cohesion `main` build, or the build
  the dispatch names (`workflow_dispatch` input `cohesion-version`: a version, `pinned`, or `#<pr>`). Each result is
  converted to two series per benchmark, time (ns) and allocated bytes, and appended to the history on the
  `gh-pages` branch with [github-action-benchmark](https://github.com/benchmark-action/github-action-benchmark).
  Every data point records the cohesion package version and commit it measured. Only `main` builds are recorded; a
  measured pull request build appears in the run summary and artifacts.
- **The weekly run is queued on Sundays at 12:17 UTC**, ahead of the self-hosted machines' Monday 00:00-08:00 UTC
  window. GitHub started the scheduled runs of October to December 2026 7 to 15 hours late, after the window had closed; queued legs
  wait for the machines and start when they boot.
- **Regressions**: compared with the previous run, a benchmark that got slower than the time threshold, or allocates
  more than the allocation threshold, comments on the commit and fails the run. Allocations are deterministic, so
  their threshold is tight; time on shared runners is noisy, so its threshold is loose. Both are workflow
  variables (`BENCHMARK_TIME_THRESHOLD`, `BENCHMARK_ALLOCATION_THRESHOLD`), as is the runner
  (`BENCHMARK_RUNNER`): point it at a dedicated self-hosted machine to tighten the time threshold.
- Charts: the repository's GitHub Pages site (Settings → Pages → deploy from branch `gh-pages`, folder `/`).

## The dashboard

The site root is a dashboard over that history: every area's movement since the previous run on one screen, a
sidebar to each area, and a benchmark's own chart on demand. Time and allocations are shown side by side
throughout, and the **Time / Allocations** toggle decides which one the overview sorts by and the sparklines
draw.

Inside an area the benchmarks are split by what they measure:

- **Measured against a counterpart** — the `Method` / `Method_Counterpart` pairs this document asks for. These
  carry the number the comparison exists to produce, Cohesion ÷ the counterpart, for time and for allocations;
  below 1× is Cohesion ahead. A subject measured against more than one counterpart shows each, worst first.
- **Measured on its own** — a Cohesion API with nothing to compare against, where only the movement between runs
  means anything.

A **Measured on** row of chips picks the leg (above), and the whole dashboard follows it: the sidebar, the
overview and the area views all show that leg alone. The chip count says how many areas recorded on it, because
the non-baseline legs are partial by design — AOT measures only the opted-in cases. The row hides itself when
only the baseline has ever recorded, so a repository that runs one leg is not offered a choice of one. An area
view names the leg it is showing and links to the same area on the others; those are links rather than another
column, because numbers from two machines do not belong in one comparison.

**Expanding a benchmark charts its legs together.** Above the per-leg charts, one chart for time and one for
allocations overlay every leg that recorded this benchmark, on shared axes, with each leg's latest value in the
legend — this is where an operating system or framework difference is actually visible. Points are placed by
**date**, not by position, because the legs record different numbers of runs and lining them up by index would
put one machine's Monday beside another's Thursday. The chart is omitted when only one leg has the benchmark,
so a single-leg repository sees exactly what it sees today.

A **Compare across** dropdown picks the axis: *Every leg*, or one of operating system, framework and runtime.
Choosing an axis shows only the legs that differ along **that axis alone**, holding the others at baseline, and
names each line by its value on it (`linux`, `windows`, `macos`). This is the difference between a comparison
and a pile of lines: a leg such as `windows, aot` differs along two axes at once, so it belongs in *Every leg*
and in neither single-axis view — including it would make a Windows-versus-Linux reading silently also a
JIT-versus-AOT one. Only axes the legs actually vary along are offered, the choice is one setting for the page
(changing it redraws every open benchmark, so two charts never answer different questions), and the dropdown
appears only where there is more than one leg.

That split is derived from the names, so naming a counterpart after itself is what puts a benchmark in the first
group. A suffixed name with no unsuffixed sibling stays a benchmark in its own right.

```
site/index.html                       the source; one static page, no dependencies and no build step
  -> gh-pages:/index.html             published by .github/workflows/site.yml on a push that changes site/
     gh-pages:/history/data.js        written by github-action-benchmark; the dashboard reads it in the browser
     gh-pages:/history/index.html     the raw per-benchmark charts, still there, linked from the footer
```

The two halves never write the same files: `benchmarks.yml` owns `history/`, `site.yml` owns the root. Because
the page reads `data.js` at load time, recording a run never needs the page republished — only a change to the
page itself does.

Working on it: `site/` has no build step, so open `site/index.html` over HTTP with a copy of the published
`history/data.js` beside it (`site/history/data.js` is git-ignored for exactly this). A few conventions worth
keeping if you edit it:

- **Derive, never hardcode.** Areas, scopes, benchmark names and units all come out of `data.js`, so a new area
  appears on the dashboard the first time it records, with no edit here.
- The allocation recorder names its benches `<Method> - allocated` and the time recorder does not; the page
  strips that suffix so one benchmark is one row with both metrics. Both recorders run on every recorded
  commit even when one of them alerts, so the two series stay the same length; a row showing a trend for one
  metric and not the other means a recording job failed, not that the benchmark skipped a metric.
- An area's headline is the **median** ratio across its benchmarks, so one noisy outlier cannot move it, and a
  change under 2% reads as flat. The red dot is the workflow's own alert threshold.
- Counterparts are found by pairing `Method` with `Method_Suffix` inside the same class and parameters. Only a
  suffixed name beside an unsuffixed sibling counts, so `Parse_Large` on its own is not read as a rival.
- It must survive an empty or missing `data.js` (the state before the first recording run) without throwing.
- Each view carries a collapsed **How to read this table** panel and every column header a tooltip. The one
  thing they exist to prevent is reading Δ as vs: Δ is this benchmark against its own previous run, vs is
  Cohesion against its counterpart inside the latest run. Add or rename a column and that panel is part of the
  change.
