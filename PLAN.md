# Plan: the remaining PRs

What is left on the roadmap, cut into pull requests. DESIGN.md stays the source
of truth for the design; this file is the order of work, and each PR deletes its
own section when it merges. Written 2026-12-23 against `71aceb5`.

| # | PR | Repository | Depends on | Closes |
|---|---|---|---|---|
| 1 | Serve on HTTP 2 | Loki | – | #34 |
| 2 | Export a way to release a chunk iterator | CausalFrames | – | |
| 3 | Close source files when a run is cancelled | Loki | 2 | |
| 4 | Key selector and lag count in the diagnostics panel | Loki | – | |
| 5 | Seasonal models in the UI | Loki | 4 | |
| 6 | Quick fit and promote to node | Loki | 4, 5 | |
| 7 | Tables, prelude and summarizer options in the browser | Loki | – | |
| 8 | More diagnostics | Loki | 4 | |
| 9 | Undo and redo | Loki | 7 | |

PRs 1 to 3 are maintenance. PRs 4 to 9 are Milestone 5. Independent PRs can be
taken in any order; the numbering is the recommended one.

**Milestone 3 is marked done, but parts of it were never built.** DESIGN.md
describes these as existing, and there is no code for them in `web/src`:

- the key selector for keyed frames (`Loki.keyvalues` exists, but no route
  serves it) — PR 4
- quick fit, and promote to node — PR 6
- the session bar's tables and prelude (`api.uploadTable` exists and nothing
  calls it; no route sets the prelude) — PR 7

DESIGN.md also says a diagnostic suggests a Box–Cox `λ`; none does (PR 8).

## Every PR

- Lands as focused commits on a branch, each carrying its own DESIGN.md edit.
- A new exported name goes in DESIGN.md's export list, an `@docs` block and the
  precompile workload.
- A new control has a tap path, a 44 pt target, and a test in both Playwright
  projects. It uses the tokens already in `theme.css`.
- Passes the Julia suite, the docs build, vitest, lint, `format:check` and
  Playwright.

## 1. Serve on HTTP 2

DESIGN.md pins HTTP.jl to 1.x because HTTP 2's WebSocket server could not share a
port with the REST API. **That is no longer true.** A probe against HTTP 2.18.0
served a `Router` and a WebSocket from one `HTTP.listen!` handler on one port,
refused an upgrade with a 403, and force-closed with a socket open.

**Changes**, in `src/server.jl`:

- `HTTP.serve!(…; stream = true, verbose = -1)` becomes `HTTP.listen!`. It still
  takes `listenany`; check whether port 0 needs it.
- `req.body = read(stream)` throws, because a request's body type is now fixed.
  Build a new `HTTP.Request(method, target, headers, body)` instead.
- `HTTP.method(req)` is gone; use `req.method`. It is the only `HTTP` name used
  in `src/` or `test/` that no longer exists.
- `req.body` is now a `BytesBody`, not a `Vector{UInt8}`. The routes that read
  it (`readjson`, the context `PUT`, the table upload) need bytes.
- Pass `allow_h2c = false`. A WebSocket upgrade only works on HTTP/1.1, and
  `checkhost` accepts a request with no `Host`, so HTTP/2 requests should not
  reach it untested.
- Handlers now run on Julia's `:interactive` threads. Diagnostics, `write!` and
  `freeze!` compute inside a handler and would hold up the socket, so move that
  work to the default pool with `fetch(Threads.@spawn …)`. Check that the
  origin (`withorigin`) and the error type both survive the move.

**Compat:** `HTTP = "2.18"`, dropping 1.x rather than supporting both APIs.
Raise the ModelContextProtocol bound to the first version that allows HTTP 2;
0.7.3 does.

**Tests:** the existing server, MCP and Playwright suites cover the behaviour.
Add one request carrying an uploaded body, and one showing the socket still
answers while a slow diagnostic runs. Repeat the phone check through
`tailscale serve` by hand, since CI cannot.

**DESIGN.md:** replace the paragraph on the 1.x pin.

## 2. Export a way to release a chunk iterator (CausalFrames)

When a `runchunks` iteration stops early, a file source keeps its file open until
garbage collection. CausalFrames already has the hook, `abandon!`, but it is
internal, and Loki may use exported names only.

**Changes:** export and document one generic function that both releases an
iterator from `runchunks` and can be extended by a wrapper around one. Exporting
`abandon!` itself is the smallest change. It is already required to be
idempotent and harmless on an exhausted iterator; the docstring should say so,
and that an abandoned sink leaves its file unfinished.

**Tests:** a `readjls` file is closed after an early stop, and after `head` stops
above a wrapper that forwards the call.

## 3. Close source files when a run is cancelled

**Changes:**

- `streamjob` (`src/session.jl`) releases its iterator in a `finally`, so a
  cancel, an error and a normal end all close the file.
- `TaggedChunks` (`src/compile.jl`) forwards the release to the iterator it
  wraps. Without this, `head` over any Loki node still leaks.
- Check `cachedsource`, `insample` and `fitonce`, the other `runchunks` callers.

**Tests:** cancel a run over a `readjls` source and check the file is closed
without a garbage collection; the same for `head` over a file node.

## 4. Key selector and lag count in the diagnostics panel

Every diagnostic already takes `key` and the correlograms take `lags`; the
browser sends neither. On a keyed frame it therefore mixes every key into one
series.

**Changes:**

- A route returning `keyvalues` for a watched port and chosen columns, with its
  limit reported when the list is cut short.
- The panel gets a key-column picker, a value picker and a lag count, and keeps
  the choice while the watched port stays the same.
- Preselect the node's own `key` parameter when it has one.
- Pass the key to the table preview too.

**Watch for:** `querykey` splits on `,` and `=`, so a key value containing either
cannot be selected. Fix the encoding here, before the browser depends on it.

**Tests:** the route on multi-chunk and single-chunk frames; key values holding
`,` and `=`; a Playwright spec on a two-key table.

## 5. Seasonal models in the UI

The model side is finished: `fit`, `fitarma` and `arma` all take
`seasonal_order`. In the browser it is a text box expecting four numbers separated
by commas, and dropping one sends a three-element list.

**Changes:**

- A new `x-loki` hint for model orders. `ParamField` draws `order` as three
  labelled number fields (p, d, q) and `seasonal_order` as four (P, D, Q, s).
  The stored value stays the same list, so saved sessions and MCP are unaffected.
- Catch an invalid order in the form: `s` must be at least 2 when P, D or Q is
  nonzero.
- Mark the seasonal lags on the ACF and PACF, and widen the default lag count to
  cover at least two seasons when the period is known.
- Offer a seasonal difference (`difference` with `lag = s`, which exists).
- Measure how fit time grows with `s` before choosing a limit to warn at. The
  model's state grows with the period, so a daily cycle in minute data
  (`s = 1440`) may be impractical.

**Tests:** vitest for the order fields; Playwright builds a seasonal fit on a
seasonal series by tap and reads the residual panel; the exported script
reproduces it.

## 6. Quick fit and promote to node

**Changes:**

- `Loki.suggestorders`: propose p and q from the PACF and ACF cut-offs, and P and
  Q from the seasonal lags when a period is given. It returns the evidence with
  the suggestion and says when neither function cuts off cleanly.
- Quick fit: from any series port, show the proposal, then add the fit node, wire
  it, run it and open its residual panel. The MCP tool `fit_insample` already
  adds and wires a fit; move that into a function both call.
- Promote to node: Series and Distribution offer a rolling mean and standard
  deviation, added as an `addrollingcolumns` node. No other diagnostic offers it;
  DESIGN.md's "each causal diagnostic" is narrowed to say so.

**Tests:** suggestions on simulated AR, MA and seasonal series with known orders;
the browser flow in both Playwright projects.

## 7. Tables, prelude and summarizer options in the browser

**Changes:**

- A tables band off the session bar, like the contexts one: list tables with rows
  and columns, and upload a CSV or parquet.
- A prelude band using the existing code editor, with a new route over
  `setprelude!`. An error in the prelude is shown there and changes nothing.
- Fields for a summarizer's options. The form offers only a name and columns, so
  `FitARMA`, `LinearRegression` and `Moment` cannot be configured from the
  browser, and nor can a `fitonce` node that uses them. Publish each
  summarizer's options from the registry rather than repeating them in
  TypeScript.

**Tests:** upload a table and run a node on it; define a function in the prelude
and use it in a node; configure `fitonce` with `FitARMA`.

## 8. More diagnostics

In order of value; split the PR if it grows.

1. **Box–Cox `λ`** by maximum likelihood, with its interval. DESIGN.md already
   promises it, and it offers a `boxcox` node with the value filled in.
2. **Cross-correlation** of two columns, for finding which lag of one series
   leads another.
3. **Periodogram**, to find a period when it is not known. Feeds PRs 5 and 6.
4. **Seasonal decomposition** into trend, season and remainder. Look first at
   SeasonalTrendLoess, already an indirect dependency through StateSpaceModels.

Each one is a function returning a `DiagnosticResult`, an entry in
`DIAGNOSTICKINDS` (which gives it a route and MCP access), a trace builder in
`Plot.tsx` and a tab. The tab row already holds eight, so settle how it scales on
a phone first.

**Tests, for each:** a reference value; multi-chunk against single-chunk; short,
constant and all-`missing` series; an irregular `:time` warns.

## 9. Undo and redo

**Design.** One shared, linear history on the `Session`, recorded where every
mutation already passes: the command layer, under the lock. The browser and the
agent edit one graph, and a history each would need rules for undoing an edit the
other has since built on.

- An entry holds the state before the edit (graph, contexts and prelude), the
  change's name and its origin. Graphs are small, so copies are simpler and safer
  than an inverse for every command.
- **Tables are not in the history.** They are data and may be large; undo leaves
  them in place.
- Steps that belong together are one entry: quick fit, `fit_insample`, and
  repeated moves of one node.
- The browser can undo anything. The MCP `undo` refuses unless the last change was
  the agent's own, so an agent cannot take back the user's edit.
- A new edit clears redo. Opening a file or resetting clears both, so neither can
  be undone. The history is
  capped and is not saved in `.loki.json`.
- Node ids are never reused, so `nextid` is not rolled back.
- Undo invalidates only the nodes whose upstream hash changed. A move invalidates
  nothing.

**Changes:** `Loki.undo!` and `Loki.redo!`; two routes; whether each is available,
and what it would undo, in the graph response; buttons in the session bar and
keyboard shortcuts that leave text fields alone; MCP tools `undo` and `redo`.

**Tests:** for each command, edit then undo gives back the same graph JSON, and
redo restores the edit; the MCP `undo` refuses after a
user's edit; a run in flight during an undo cannot store a stale
result; an agent's edit undone from the browser arrives as an event.

**DESIGN.md:** move undo and redo out of "Open questions".

## Waiting on others

**#32, MatrixEquations 3.** StateSpaceModels 0.8.0, the latest release, allows
only version 2, and so does its default branch. Loki uses one function,
`lyapd`. Leave the PR open and revisit when StateSpaceModels moves.

## Decisions made

Settled 2026-12-23, and written into the PRs above:

- **PR 6:** only Series and Distribution offer promote to node.
- **PR 9:** the agent may undo only its own latest change.
- **PR 9:** opening a file clears the history and cannot be undone.

## Not planned here

DESIGN.md's other open questions: moving `Lags`, `EMA` and `difference` to
CausalFrames, shipping the web bundle to users without Node, and checking
Tailscale identity headers.
