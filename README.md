# Hi, I'm Giulliano

I'm a lead software engineer. I build free, open-source MCP servers, skills and plugins for Claude, and I'm learning more about AI engineering along the way.

[LinkedIn](https://www.linkedin.com/in/giulliano/) · [X / Twitter](https://x.com/giumacedo)

## MCP servers

### For AI developers

| Project | What it does |
|---|---|
| [stalemodel](https://github.com/GillMacedo/stalemodel) | Catch outdated AI model names in code, and look up current models, prices and limits |

### For backend and databases

| Project | What it does |
|---|---|
| [slowplan](https://github.com/GillMacedo/slowplan) | Find why a PostgreSQL query is slow from its EXPLAIN output, without connecting to your database |
| [stuckgo](https://github.com/GillMacedo/stuckgo) | Find what a stuck or leaking Go program is waiting on from a goroutine dump, without connecting to it |

### For business data

These work on your local CSV files.

| Project | What it does | For |
|---|---|---|
| [tiedout](https://github.com/GillMacedo/tiedout) | Match bank statements to invoices from CSV files | Bookkeeping |
| [samecontact](https://github.com/GillMacedo/samecontact) | Find duplicate customers and contacts in CSV exports | CRM and sales |
| [chargescout](https://github.com/GillMacedo/chargescout) | Find subscriptions, price increases and double charges in a bank statement CSV | Business spending |
| [runwaystock](https://github.com/GillMacedo/runwaystock) | Find what to reorder, stockout dates and dead stock from sales and stock CSVs | Inventory |
| [lapsewatch](https://github.com/GillMacedo/lapsewatch) | Find customers who stopped buying, and the revenue at risk, from an orders CSV | Customer retention |
| [latepayers](https://github.com/GillMacedo/latepayers) | See who owes you money, how late each invoice is, and who to chase first, from an invoice CSV | Accounts receivable |

## Skills and plugins

### Backend and operations

| Project | What it does | Type |
|---|---|---|
| [beforeitbroke](https://github.com/GillMacedo/beforeitbroke) | Build an incident timeline of what changed before production broke, from git, GitHub and Kubernetes | Skill |
| [kubestepup](https://github.com/GillMacedo/kubestepup) | Plan a Kubernetes upgrade one minor version at a time and find what would block it | Skill |
| [whyredci](https://github.com/GillMacedo/whyredci) | Explain a failed GitHub Actions run, and whether it looks new, already failing or flaky | Skill |
| [gosturdy](https://github.com/GillMacedo/gosturdy) | Find production risks in a Go service: missing timeouts, no graceful shutdown, unlimited database pools | Skill |
| [missingenv](https://github.com/GillMacedo/missingenv) | Find environment variables your code reads but your deploy files don't set | Skill |
| [stillused](https://github.com/GillMacedo/stillused) | Find columns and tables your migrations drop or rename while code still uses them | Skill |
| [racesift](https://github.com/GillMacedo/racesift) | Groups and ranks Go race detector reports from go test -race output, and shows races a branch added | Skill |
| [godebugdiff](https://github.com/GillMacedo/godebugdiff) | Lists GODEBUG defaults that change when you raise the go line in go.mod, and which binaries import each affected package | Skill |
| [initblame](https://github.com/GillMacedo/initblame) | Finds which packages and modules make a Go program slow to start, from GODEBUG=inittrace=1 output, with import chains and before/after compare. | Skill |
| [escapediff](https://github.com/GillMacedo/escapediff) | Lists the new heap escapes, lost inlining and parameter leaks a Go change adds, by building the base branch and your change | Skill |
| [seriesdiff](https://github.com/GillMacedo/seriesdiff) | Compares Prometheus /metrics from two builds and lists removed metrics, label changes and cardinality growth, with the alerts that use them. | Skill |
| [buildinfodiff](https://github.com/GillMacedo/buildinfodiff) | Compares two Go release binaries and flags dirty builds, downgrades, local replaces and changed build settings or DefaultGODEBUG | Skill |
| [shuffleblame](https://github.com/GillMacedo/shuffleblame) | Finds the earlier Go test that makes another test fail under go test -shuffle or in CI, with a two-test reproduce command | Skill |
| [fuzzsift](https://github.com/GillMacedo/fuzzsift) | Runs each Go fuzz corpus entry alone, groups the failures by panic and stack frame, and gives the smallest entry and a go test command for each | Skill |
| [pgostale](https://github.com/GillMacedo/pgostale) | Checks if a Go PGO profile (default.pgo) still matches the code and names the functions and call sites that refactors broke. | Skill |
| [whyrebuilt](https://github.com/GillMacedo/whyrebuilt) | Explains why Go rebuilds everything in CI with the build cache restored, by comparing the cache key inputs of two runs | Skill |
| [unstamped](https://github.com/GillMacedo/unstamped) | Checks that Go -ldflags -X version stamps really land, in source or in a built binary, because the linker ignores wrong targets silently | Skill |
| [wontexec](https://github.com/GillMacedo/wontexec) | Checks that a program will start in a container image: loader, architecture, shared libraries, glibc versions, image user, Go certs and zones | Skill |
| [neverbuilt](https://github.com/GillMacedo/neverbuilt) | Finds Go files CI never compiles because of build tags, platform files or cgo, and checks whether they still compile | Skill |
| [rbacgap](https://github.com/GillMacedo/rbacgap) | Finds API calls in a Go Kubernetes operator that its kubebuilder RBAC markers or Role YAML don't grant, and markers controller-gen ignores | Skill |
| [embedgap](https://github.com/GillMacedo/embedgap) | Finds Go embed.FS reads that fail at run time: paths //go:embed never included, skipped _ and . files, wrong fs.Sub, empty ParseFS | Skill |
| [wontpatch](https://github.com/GillMacedo/wontpatch) | Finds Kubernetes manifest changes that helm upgrade and kubectl apply reject as immutable, from rendered files, before you deploy. | Skill |
| [jsonbreak](https://github.com/GillMacedo/jsonbreak) | Finds JSON breaking changes in Go structs between two revisions: renamed or removed json keys, type changes, new omitempty or nullable fields | Skill |
| [logbreak](https://github.com/GillMacedo/logbreak) | Finds Go slog, zap and logr changes that break log-based alerts: reworded messages, renamed keys, changed value kinds and lowered levels | Skill |
| [whybumped](https://github.com/GillMacedo/whybumped) | Explains why Go dependency versions and the go directive changed between two revisions, naming the module that required each new version | Skill |
| [golimits](https://github.com/GillMacedo/golimits) | Checks GOMEMLIMIT, GOGC and GOMAXPROCS in Kubernetes manifests against container limits, before a Go pod crashes or gets OOMKilled | Skill |
| [flaggap](https://github.com/GillMacedo/flaggap) | Checks the flags Kubernetes manifests pass to a Go program with its own flag, pflag or cobra parser, before the pod crash-loops | Skill |
| [cgostub](https://github.com/GillMacedo/cgostub) | Finds Go dependencies that become stubs, fall back or stop building with CGO_ENABLED=0, per target, confirmed with a real go build. | Skill |
| [bucketgap](https://github.com/GillMacedo/bucketgap) | Finds Prometheus alerts and Grafana queries whose le or quantile values match no series, checked against real /metrics output | Skill |
| [neverran](https://github.com/GillMacedo/neverran) | Lists Go tests no CI run ran: nested modules, build-tagged files, TestMain early exits, and tests skipped everywhere | Skill |
| [straykeys](https://github.com/GillMacedo/straykeys) | Finds YAML and JSON config keys a Go program silently ignores, by checking them against its struct for yaml.v3, encoding/json, viper and koanf. | Skill |
| [probegap](https://github.com/GillMacedo/probegap) | Checks Kubernetes liveness, readiness and startup probes against the Go server's real routes, ports and listen addresses | Skill |
| [panelgap](https://github.com/GillMacedo/panelgap) | Finds Grafana panels that will show No data and alerts that can't fire, by checking their PromQL against a real metrics scrape | Skill |
| [unexpanded](https://github.com/GillMacedo/unexpanded) | Finds Kubernetes $(VAR) and ${VAR} references in env, args, probes and hooks that kubelet leaves as written, from manifests or helm template output. | Skill |
| [lostspans](https://github.com/GillMacedo/lostspans) | Checks OTEL_ variables in Kubernetes, Compose and .env files for settings that silently lose traces, metrics and logs | Skill |
| [unscraped](https://github.com/GillMacedo/unscraped) | Finds ServiceMonitors, PodMonitors and PrometheusRules that Prometheus Operator silently ignores, from manifests or helm template output | Skill |
| [schemaclash](https://github.com/GillMacedo/schemaclash) | Finds OpenTelemetry Go resource merges that fail with conflicting Schema URL after an SDK or semconv upgrade, before the service starts. | Skill |
| [grpcgap](https://github.com/GillMacedo/grpcgap) | Finds gRPC method name strings and service configs in Go code that match no linked method, or that grpc-go silently ignores. | Skill |
| [draingap](https://github.com/GillMacedo/draingap) | Checks that a Go HTTP service drains requests before Kubernetes kills it: SIGTERM handling, Shutdown contexts, and preStop plus deadline vs the grace period. | Skill |
| [neverfired](https://github.com/GillMacedo/neverfired) | Finds Prometheus alerts no promtool test shows firing, and promtool tests that pass without checking anything | Skill |
| [idlegap](https://github.com/GillMacedo/idlegap) | Finds Go servers whose idle timeout is shorter than the ALB, ingress-nginx or GKE load balancer in front, a cause of random 502s | Skill |
| [neverapplied](https://github.com/GillMacedo/neverapplied) | Finds SQL migrations that golang-migrate, goose or dbmate will skip, refuse or run out of order, by comparing a branch's migrations folder with main. | Skill |
| [overselect](https://github.com/GillMacedo/overselect) | Finds Kubernetes Services, PodDisruptionBudgets and workload selectors that match the pods of more than one workload, from manifests or Helm output | Skill |
| [toomanypings](https://github.com/GillMacedo/toomanypings) | Finds grpc-go client keepalive settings that the server answers with GOAWAY too_many_pings, by reading Go source. | Skill |
| [toomanyclients](https://github.com/GillMacedo/toomanyclients) | Checks that Go services' Postgres pools fit max_connections across Kubernetes replicas, HPA maximums and rollouts, from source and manifests | Skill |
| [waitedon](https://github.com/GillMacedo/waitedon) | Reads a Go execution trace as text: lock, channel and network waits by call site, CPU starvation, GC pauses and slow tasks | Skill |
| [testinprod](https://github.com/GillMacedo/testinprod) | Finds testing, testify, gomock, Testcontainers and test helpers linked into Go production binaries, with the import chain and the file to change. | Skill |
| [panicsift](https://github.com/GillMacedo/panicsift) | Finds and groups Go panics, fatal errors and silent net/http recovered panics in Kubernetes and CI logs, with code location, pods and times. | Skill |
| [replacedrift](https://github.com/GillMacedo/replacedrift) | Finds go.mod replace directives that keep Go dependencies older than other modules require, stopped applying, or do nothing | Skill |
| [tooldrag](https://github.com/GillMacedo/tooldrag) | Finds Go dependencies that tool directives and tools.go raise in your binaries, and modules in go.mod only for tools | Skill |
| [promvet](https://github.com/GillMacedo/promvet) | Finds Prometheus client_golang metrics in Go code that panic on label mismatches or duplicate names, or never reach /metrics | Skill |
| [muxclash](https://github.com/GillMacedo/muxclash) | Finds Go ServeMux routes that panic at startup, including ones behind a flag or added by a dependency, plus dead legacy routes and empty PathValue names | Skill |
| [quotagap](https://github.com/GillMacedo/quotagap) | Checks Kubernetes manifests against a namespace's ResourceQuota and LimitRange before deploy, without a cluster | Skill |
| [genstale](https://github.com/GillMacedo/genstale) | Finds Go generated code (protobuf, gRPC, stringer, deepcopy) that no longer matches its source, without running the generators | Skill |
| [gostrain](https://github.com/GillMacedo/gostrain) | Reads /metrics scrapes of a Go service and reports GC thrashing, goroutine leaks, CPU at GOMAXPROCS and memory outside the heap | Skill |
| [keygap](https://github.com/GillMacedo/keygap) | Finds ConfigMap and Secret keys, names, namespaces and subPaths in rendered Kubernetes manifests that would stop pods from starting | Skill |
| [jsonv2diff](https://github.com/GillMacedo/jsonv2diff) | Compares encoding/json and encoding/json/v2 on your real JSON payloads and Go types, and names the v1 option behind each difference. | Skill |
| [nonrootgap](https://github.com/GillMacedo/nonrootgap) | Finds containers kubelet will refuse under runAsNonRoot, from rendered manifests plus Dockerfiles or image configs | Skill |
| [fixturegap](https://github.com/GillMacedo/fixturegap) | Finds Go testdata files no test opens or embeds: orphaned golden files, table cases a glob stopped matching, files a Walk filter skips. | Skill |
| [writecut](https://github.com/GillMacedo/writecut) | Finds Go SSE, NDJSON, proxy and MCP handlers that an http.Server WriteTimeout or TimeoutHandler cuts off | Skill |
| [scaleclash](https://github.com/GillMacedo/scaleclash) | Finds Kubernetes workloads that set spec.replicas under an HPA or KEDA ScaledObject, so every kubectl apply or Helm upgrade resets the count | Skill |
| [annogap](https://github.com/GillMacedo/annogap) | Finds Kubernetes annotations in a place where nothing reads them, such as pod annotations on a Deployment or Helm hooks in a pod template | Skill |
| [tracesplit](https://github.com/GillMacedo/tracesplit) | Finds where OpenTelemetry traces split between Go services: missing propagator, uninstrumented HTTP and gRPC clients and servers, lost request context | Skill |
| [pkgclash](https://github.com/GillMacedo/pkgclash) | Finds the Go package whose tests break another package's tests when go test ./... runs them at the same time, with a reproduce command | Skill |
| [whyreran](https://github.com/GillMacedo/whyreran) | Explains why go test ran tests again instead of (cached): compares two runs and names the changed file time, content, env var or flag. | Skill |
| [schedsift](https://github.com/GillMacedo/schedsift) | Reads Go schedtrace and gctrace output and reports CPU saturation, GOMAXPROCS above the CPU limit, thread pile-ups and GC trouble | Skill |
| [logclash](https://github.com/GillMacedo/logclash) | Finds Go slog and zap log keys logged with different JSON types, which cause Elasticsearch and OpenSearch mapping conflicts | Skill |
| [govulndiff](https://github.com/GillMacedo/govulndiff) | Compares govulncheck reports for a base branch and a PR and lists the Go vulnerabilities the change makes reachable or fixes | Skill |

### Claude Code

| Project | What it does | Type |
|---|---|---|
| [permwhy](https://github.com/GillMacedo/permwhy) | Debug Claude Code permission prompts and lint the allow and deny rules in `settings.json` | Plugin |

## Templates

### Agent harnesses

| Project | What it does |
|---|---|
| [shiftbaton](https://github.com/GillMacedo/shiftbaton) | Run Claude Code in long headless shifts with file handoff, a spend limit and a kill switch |

## Install

MCP servers, skills and plugins install as Claude Code plugins:

```bash
claude plugin marketplace add GillMacedo/lapsewatch
claude plugin install lapsewatch@lapsewatch-marketplace
```

Swap `lapsewatch` for any of those repos. MCP servers also run through `npx`, and for templates, click **Use this template** on GitHub.

## What I'm learning

- AI engineering
- Building MCP servers, skills and plugins that agents can find and use

## Links

- LinkedIn: [giulliano](https://www.linkedin.com/in/giulliano/)
- X / Twitter: [@giumacedo](https://x.com/giumacedo)
