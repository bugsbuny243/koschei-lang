# Changelog

## 0.27.0 — 2026-12-19

- **Koschei Lang is now open source under the Apache License 2.0.** The compiler, runtime, Core Library, tools, documentation, examples and `kcage` are free for any use, commercial use included, and may be modified and redistributed. Koschei Forms (`products/forms/`) keeps its own commercial license. Rights granted earlier under the MIT License and the Koschei Lang License 1.0 are not revoked (`NOTICE`). Code contributions are accepted under Apache-2.0.
- `cage/`: kcage prototype, running any program under a Koschei-style capability manifest (Landlock, network namespace with an allow-listing proxy, empty environment, seccomp for AF_UNIX sockets, chmod/chown/xattr and io_uring).

## 0.26.0 — 2026-11-26

- **Hardening:** literal scope pinning now covers server bind addresses (`ServeRoot.allow`) and persistence files (`PersistRoot.allow`, compared in canonical form), so every broker domain is pinned where the program uses literals.

## 0.25.0 — 2026-11-24

- **Fix:** since 0.22.0 a native program that created a disk token and never used it was refused by the broker (`KS5002`), while `ks run` accepted it. Broker grants now count tokens a program creates, not only tokens it uses.
- **Hardening:** the broker pins disk prefixes, environment names and network origins to the program's string literals. Where every request of a kind takes a literal, a compromised worker cannot open any other directory, read any other variable or reach any other origin. Prefixes computed at run time are not pinned.

## 0.24.0 — 2026-11-24

- **Security fix:** the ownership checker evaluated a `while` condition as if it ran once, so `while n < 2 && takes(tok)` could hand the same capability token out on every iteration. Moves in a `while` condition are now checked as part of the loop (`KS3932`). Found by the new ownership soundness fuzzer.
- `docs/OWNERSHIP_MODEL_V1.md` specifies the ownership rule; `tools/fuzz/affine_fuzz.py` checks the checker against a path-exhaustive oracle on every pull request and nightly. 1.0 gate 4 is closed.

## 0.23.0 — 2026-11-24

- **Security fix:** a registry could hide a yank. The client read yank state only from the index, so an index rolled back after a yank served the yanked version to new installs even though the public log recorded it. The client now derives yank state from the log and refuses an index that disagrees (`formal/tla/RegistryLog.tla`).
- Formal models complete: package update rule, broker confinement and registry log, all checked by TLC.

## 0.22.0 — 2026-11-23

- **Security fix:** the native capability broker served disk and environment requests to any worker. A compromised worker (still under seccomp) of a program with no such authority could obtain a writable scope or read environment variables. The compiler now passes the program's broker grants (`DiskReadCaps` → disk read, `DiskCaps` → disk read and write, `EnvCaps` → environment), and the broker ends the conversation on any other request. Found by `formal/tla/BrokerConfinement.tla`; reproduced on a real binary in `tests/test_broker_grants_v1.py`.
- Formal models: `formal/tla/PackageUpdate.tla` (package update rule against a hostile registry) and `formal/tla/BrokerConfinement.tla`, checked by TLC in the `formal` workflow; every modelled check is shown to be load-bearing.

## 0.21.0 — 2026-11-23

- **Security fix:** `ks workspace build` produced native binaries with the legacy AST-Go backend, which runs disk, network, serve and persistence effects inside the program's own process. `ks build` already refused that backend (`KS4004`). Workspace builds now use the same confined MIR-Go backend, whose effects cross the capability broker under seccomp, and fail closed with `KS4004` otherwise.
- Native binaries support `PersistCaps` (`caps.persist.allow`, `load`, `commit`) and `ServeCaps.exchange` through the broker, with the interpreter's error texts. Every repository program and every workspace `main` now builds natively, which closes 1.0 gate 2.

## 0.20.0 — 2026-11-23

- Package signatures and a public log, phase 3 of `docs/PACKAGES_V1.md`: `ks pkg keygen`, `ks pkg publish --key`, `ks pkg sign`, `ks pkg sync --allow-new-signer`, and `[policy] require_signed`. Versions are signed with Ed25519 by the package's owners; the lock pins the signer and refuses a change; `registry/log.jsonl` is a hash-chained record of every publish, sign and yank whose head the lock pins, so rewritten history is refused. Ed25519 is a dependency-free RFC 8032 implementation (`koschei/ed25519_v1.py`), checked against the RFC vectors and OpenSSL and stricter about small-order keys. Koschei still has no runtime dependencies.
- The 1.0 release plan now tracks the status of all seven gates. Gate 3 is closed by scoping: self-hosting is not a 1.0 goal (owner decision), with the reasons and what 1.0 promises instead.
- `tools/fuzz/capability_fuzz.py`: 15 kinds of capability misuse embedded at random depth in random code and helper chains must all be refused by `ks check`; granted disk access passed through helpers must refuse every `..`, absolute-path and symlink escape and behave the same natively. 700 attacks and 160 access programs (60 native): no findings. A small batch runs on every pull request.
- `tools/fuzz/typed_program_fuzz.py` generates well-typed programs (struct, enum with payloads, `match`, functions, loops, lists, Unicode strings, `to_int`, integer overflow) and compares `ks run` with native binaries. 1,260 programs interpreted and 350 native: no findings. A small batch runs on every pull request.
- Fuzzers in `tools/fuzz/` for source, native-vs-interpreter output, and package archives, locks, manifests and index JSON, with a per-PR smoke test and a manual `Koschei Fuzz` workflow. They found two bugs, now fixed: a lock whose `dependencies` held a list or object crashed with `TypeError`, and lock fields of the wrong type were accepted, including an `entry` pointing outside its package. Every lock and index field is validated, and the lock's version and entry must match the vendored `koschei.toml`.
- `docs/AUDIT_SCOPE_V1.md`: the brief for an independent security review (1.0 gate 7). The threat model now covers packages, the registry, typosquatting, the Go build environment and malformed toolchain input.

## 0.19.0 — 2026-11-21

- New `KS1402`: the result of a List, Map, String or Bytes method written alone on a line is refused. These values are immutable, so `items.push(x)` on its own does nothing; it now fails to compile instead of being silently ignored. Write `items = items.push(x)`.
- An unknown String method such as `"x".bytes()` now reports `KS1502` (unknown method, listing `to_bytes`) instead of the misleading `KS1306`.
- The registry has its first packages, all pure: `hexfmt` 1.0.0, `base64` 1.0.0 and `semver` 1.0.0. A new test checks on every pull request that each archive matches its index entry and each listed surface is the computed one.
- Add the package registry, phase 2 of `docs/PACKAGES_V1.md`: `ks pkg add name@version`, `ks pkg publish`, `ks pkg yank`, and `{ version = "x.y.z" }` dependencies. The registry is static files served at `https://koschei.dev/registry/` from this repository's `registry/` directory; publishing is a pull request. Clients verify the archive and package digests and recompute the surface, refusing an index that disagrees; versions are immutable, yanked versions stay installable only from a lock, and look-alike names are held for review.

## 0.18.0 — 2026-11-20

- The supply-chain demo gains a second part: the compromised package arrives as an update. `cargo build` takes it without a question; `ks pkg sync` refuses it because it adds `disk` and `net`.
- Add package dependencies, phase 1 of `docs/PACKAGES_V1.md`: `ks pkg sync`, `ks pkg list`, `ks pkg verify`. Dependencies come from a path or a git commit; each package's capability surface is computed by the compiler and locked with its SHA-256 in `koschei.packages.lock.json`. A sync that would give a package a new capability is refused until `--allow <capability>` is passed, `[policy] deny` refuses a capability outright, and a vendored package that changes after locking does not compile (`KS1606`).
- Add `docs/PACKAGES_V1.md`, the design proposal for packages (1.0 gate 6): a package's capability surface is computed by the compiler, and an update that widens it is refused until the application's author allows it.
- The stability policy (`docs/STABILITY_V1.md`) is approved and takes effect with 1.0.0. The new universe modules and `json`, `http`, `math`, `time` are listed as experimental, and the policy notes that the rules for published packages are added before 1.0.0.
- koschei.dev: while online execution is paused, `/play` redirects (302) to the home page's install section instead of answering 503. Sitemap and page links were removed earlier, but old links and crawlers still asked for `/play` several times a night and got an error page. Without a bundled product site, `/play` still serves the unavailable page.
- Pin the Go toolchain's environment in `ks build`. The default native build passed the caller's environment to `go build`, so `GOFLAGS=-toolexec=<program>` (from the environment or a `go env -w` file) ran that program around every compiler step, seven times for a hello-world build, and `GOPROXY`/`GOTOOLCHAIN` could make a build reach the network. Builds now run with `GOFLAGS=""`, `GOENV=off`, `GOPROXY=off`, `GOTOOLCHAIN=local`, `GOWORK=off` and `CGO_ENABLED=0` (workspace builds already pinned most of these and now share the same setting). Generated programs use only the standard library, so nothing else changes.

## 0.17.0 — 2026-11-19

- Fix a false `KS2401` on an element taken from a List or Map: `.hex()` on, for example, a struct's `Bytes` field read through `items.get(0)` was refused as an unauthorized `RandomCaps.hex`, because the legacy checker does not know element types. Capabilities cannot be stored in a List or Map, so such a value is never a capability; the typed HIR now checks the call, and a wrong method there is still refused (`KS1306`).
- Add the `galaxy_identity` library module: Veyra and Aevra birth and seal checks from `galaxy_identity_v1.py`, with the module's refusal reasons and byte-identical SHA-256 seals; the compiler-sealed native MIR comes in as a `GalaxyMir`. `matrix_host` feeds sealed identities into `matrix_reality`, so the Veyra → Aevra → Matrix → Hara → admission chain runs entirely in Koschei. A differential test runs random chains from the Python modules under `ks run` and as a `ks build` binary.

- Add `sha256_bytes(data)`: SHA-256 of Bytes as lowercase hex, from the host library (Python `hashlib`, Go `crypto/sha256`), beside `sha3_256_bytes`, with the same 1 MiB limit. The Python guardians seal many records with SHA-256; a Koschei port can only reproduce those digests with it. Works under `ks run`, the canonical MIR and `ks build`.
- Add the `matrix_reality` library module (Matrix universe): Matrix birth, Hara birth and Matrix/Hara admission from `matrix_reality_v1.py`, with its refusal reasons and byte-identical SHA-256 seals. A differential test generates random cases from the Python module and checks them under `ks run` and as a `ks build` binary.

- Add the `vormir` library module (Marvel universe): the pure part of the Vormir guardian in Koschei. A sacrifice commitment surrenders one authority for a different one and moves exactly one epoch forward; `admits_root` admits the next epoch's root only for the committed artifact once the surrendered authority is revoked, and refuses a hand-edited commitment. An epoch-sacrifice receipt needs two or more witnesses with distinct domains and evidence. Digests are raw 32-byte `Bytes` and every sealed digest is the SHA3-256 of the Python guardian's byte layout, so the values are identical to `vormir_sacrifice_v1.py`'s; a differential test checks random inputs under `ks run` and as a `ks build` binary. Durably tombstoning the old epoch stays in the host.

- Compile bounded queues, structured task scopes and `parallel_map` into native binaries: `bounded_queue`, `queue_try_send`, `queue_try_recv`, `queue_len`, `queue_capacity`, `task_scope`, `task_spawn`, `task_join_all`, `task_cancel`, `task_cancel_all`, `task_pending`, `task_capacity`, `task_closed` and `parallel_map`. Task scopes stay cooperative (join runs the non-cancelled tasks in spawn order), so binaries print what `ks run` prints, every KS39xx error included. `parallel_map` runs its workers in input order on one goroutine for now (same output, no parallel speed-up yet; see `docs/DETERMINISTIC_PARALLELISM_V1.md`). Of the repository's programs that `ks build` refused, one is left: it uses `PersistCaps`, which needs the native capability broker.

- Compile exact decimals into native binaries: `decimal`, `decimal_add`, `decimal_sub`, `decimal_cmp` and `decimal_text` give the values and KS3801–KS3803 messages of the Python core (the legacy Go helper's messages had drifted, so it is not reused).
- Compile generic structs into native binaries, typestate structs included. An instance carries its type arguments as `ks run` records them, so type contracts (`Settlement<Pending>`), printing, equality and field assignment match. Refused repository programs drop from 8 to 6; what remains is tasks and queues (5) and `PersistCaps` (1).

- Compile Data into native binaries: `parse_json`, `encode_json` and the `json_*` access builtins. `ks build` refused any program that used them (`KS4004`). Binaries embed the audited data-json/v1 Go core and print what `ks run` prints, parse and access errors included; `json_keys` keeps the document's key order. Refused repository programs drop from 11 to 8, and all 20 ceremony benchmark tasks now build.
- Make the Go data-json/v1 core report errors exactly like the Python one: a duplicate key or unexpected character is quoted the way Python's `repr()` quotes it (it printed `"a"` for `'a'` and broke multi-byte characters), and a bad `\u` escape is located and measured in characters. 11,500 random valid and broken documents now give the same result in both cores.
- Fix `json_int()` on a number that canonical text keeps in exponent form (`1e400`, `1.5e-7`): `ks run` stopped with an internal error. It now returns `KS3709` (outside the Int range, or not an integer).

- Compile more List and Map methods into native binaries: `sum`, `min`, `max`, `unique`, `flatten`, `chunks`, `first_difference`, `partition`, `scan` (its reducer takes the accumulator and the item) and `Map.merge`, `Map.add`, `Map.keys_sorted_by_value`. `ks build` refused any program that called one (`KS4004`); the binary now gives the same values, `Result`/`Option` shapes and error texts as `ks run`. Of the repository's programs that `ks build` refused, 21 drop to 11, and all 20 ceremony benchmark tasks but the JSON one now build.

- Fix the intermittent repository-truth failure: `test_native_serve_v1`'s parity test sent a half-written `/slow` request whose read deadline and the program's `accept()` deadline are both 4 s. On a loaded machine `ks run` could reach `accept()` after the connection arrived, so the two deadline errors came out in the other order and the outputs of `ks run` and the binary differed. The client now connects 1 s after the previous reply, so `accept()` always times out first. The servers were right; the test was not deterministic.

## 0.16.0 — 2026-11-18

- Compile `List.sort()`, `filter`, `find`, `map` and `any` into native binaries. `ks build` used to refuse any program that called them (`KS4004`), so `examples/daily.ks` ran under `ks run` but did not build. A callback is a top-level function of one parameter or a lambda, the same rule as `ks run`; the binary gives the same results and errors, including the stable sort order and the error for a mixed or non-sortable list. Storing a function value in a variable still fails closed.
- Name the failing tests when validation fails. `verify.sh` printed only the last 15 lines of a failed `unittest` run and `ks-local-validate` the last 40 lines of a failed step, so a failing case listed earlier never reached the CI log (one intermittent repository-truth failure could not be traced). Both now print the `FAIL:`/`ERROR:` lines first.
- Stop sending koschei.dev visitors to the paused playground: the home page, the agents page and both security guides pointed at `/play`, which answers 503 while hosted execution is off, and the sitemap and `llms.txt` listed it. They now point to `pip install koschei-lang` or the GitHub repository. `/play` itself still serves its "temporarily unavailable" page.

## 0.15.0 — 2026-11-17

- `ks caps` prints the manifest in the CLI's language: `--lang en` / `--lang tr` (before or after `caps`) or `KOSCHEI_LANG`, English by default as for diagnostics. It always printed Turkish, while the README showed the English text. `--json` is unchanged.
- `ks build` produces statically linked binaries: it builds with `CGO_ENABLED=0` whatever the caller's environment says. A binary that used the network or a server linked glibc for Go's C resolver, so it needed the host's dynamic loader and did not start on musl hosts or in an image holding only the binary. `tests/test_native_static_build_v1.py` reads the ELF program headers of a pure, a brokered and a network binary.
- Keep the type of a `Map` or `List` unwrapped with `or`: `let m = maps.get(i) or { ... }` followed by `m.get(key)` was refused as a missing capability (`KS2401`), because the compatibility checker sees collections erased and the element reached it untyped. The bridge from Typed HIR now passes the binding's `Map`/`List` type on; capability types are never added. Ambient authority (`disk.read` with no token) is still refused.
- Name the imported module in a diagnostic: an error found in `helper.ks` while checking `main.ks` printed as if it were in `main.ks`. The text is now `KOSCHEI ERROR: helper.ks: KS…`, and `ks check --json` reports `"source": "helper.ks"`. An error in the file that was asked for prints as before.
- Read server requests beside the program, under `ks run` and in native binaries: once the listener is open, connections are accepted and their requests read concurrently (up to `min(max_connections, 128)`), and `accept()` returns the earliest-accepted request that has arrived in full. A client that connected and sent nothing held the whole server for its deadline: three idle connections delayed every other request by 30 s with a 10 s deadline. Each now occupies one reader instead. Ordering among requests that arrive in full, the Knowhere rules, `max_connections` and every Error text are unchanged; a dropped server closes the connections it accepted but did not hand over. See `docs/SERVE_KNOWHERE_V1.md`.

## 0.14.0 — 2026-11-13

- Fix generic structs under `ks run`: an annotation such as `let page: Page<Int> = Page { ... }` was refused (`KS1301`, "found Page") because the compatibility checker sees generic structs erased, and a generic function that built an instance with its own parameters swapped (`swap<A, B>(p: Pair<A, B>) -> Pair<B, A>`) stopped with `KS3401`/`KS3106` on the canonical MIR executor. Type mismatches now print source types (`Expected Pair<Int, Int>, found Pair<Int, String>`) instead of internal nodes. Native builds still refuse generic structs.
- Add lambdas: `fn(x: Int) -> Bool { return x > 0 }` where a value is expected is an anonymous function, usable with `filter`, `map`, `any`, `partition`, `scan` or in a variable. The parser lifts it to a top-level function with a reserved `__lambda_` name, so the checker, every executor and the effect rules treat it as a named function. A lambda does not capture: using a variable of the enclosing function is `KS1103`. Both language guides gain a section.
- Run `ks run` about twice as fast. The canonical MIR executor runs its commonest instructions (arithmetic, loads, stores, bindings, calls, member access, error tests) inline instead of through a 30-step type dispatch and charges the step budget inline; the runtime capability registry is built once instead of on every member access; and parsed type texts are cached. A million-iteration loop drops from 8.5 s to 3.5 s and a call- and string-heavy program from 7.4 s to 3.3 s. Results, Error values and step counts are unchanged: `tests/test_canonical_mir_fast_path_v1.py` runs the same programs through the full dispatch and compares output and steps.

## 0.13.0 — 2026-11-13

- Add the database capability under `ks run`: `caps.db.allow(path, max_rows, max_bytes, deadline_ms)` opens one SQLite file, `exec(sql, params)` changes rows and `query(sql, params)` returns them as `Data`. SQL must be a string literal and values bind to `?` placeholders from a JSON array, so a statement built from text is `KS2462` at check time. An authorizer refuses `ATTACH` (and so `VACUUM INTO`), `PRAGMA`, virtual tables and `load_extension` (`KS3484`); rows, file size and statement time are bounded (`KS3482`, `KS3483`). `ks caps` names the file, `--deny db` refuses it, the playground and MCP server deny it by default, and `ks build` refuses it (`KS4004`). See `docs/DB_V1.md`.

## 0.12.0 — 2026-11-12

- Add `ServeCaps.reply_with(status, headers, body)` under `ks run` and in native binaries: the program sends its own response headers from a `Map<String, String>`, such as `Location`, `Set-Cookie` or `Cache-Control`. Names must be HTTP tokens and appear once, values printable ASCII, so a value can never add a header; the server keeps writing `Content-Length` and `Connection` and refuses them, `Transfer-Encoding` and the other framing headers (`KS3472`, the client gets `500`). Replies may use 301, 302, 303, 307, 308 and 401. `http.cookies` reads a `Cookie` header.
- Let a server listen on every interface: `caps.serve.allow` accepts exactly `0.0.0.0:PORT` and `[::]:PORT` besides loopback binds, under `ks run` and in native binaries, so a Koschei web application can be reached from other machines. Every budget, the strict HTTP grammar and the one-request-per-connection rule are unchanged; any other non-loopback address is still `KS2411`. `docs/SERVE_KNOWHERE_V1.md` explains running a public server.
- Add the `http` Core Library module, written in Koschei: `route` matches a request target against a pattern such as `/users/:id`, `query` and `params` read query strings and form bodies, `decode` and `decode_form` undo percent-encoding, and `escape_html` makes text safe for a page. All pure; malformed escapes and non-UTF-8 results are Error values. A test compares them with Python's `urllib.parse` and `html.escape` under `ks run` and in native binaries. Both language guides gain a section on serving HTTP.

## 0.11.0 — 2026-11-12

- Add the `json` Core Library module, written in Koschei: `string`, `int`, `float`, `bool`, `null`, `array` and `object` build JSON text, with every control character, quote and backslash escaped; `float` refuses infinity. A test reads every ASCII character and multi-byte UTF-8 back through Python's `json` parser, and the native binary prints the same bytes.
- Fix `parse_json` and `encode_json` in programs that import a module: those run on the canonical MIR executor, whose builtin allowlist never had them, so the first call stopped with `KS3101`.
- Add the `time` Core Library module, written in Koschei: `utc`, `from_utc`, `iso_utc`, `iso_utc_ms`, `date_utc`, `is_leap_year`, `days_in_month` and duration helpers. Pure calendar arithmetic on UTC milliseconds since 1970, years 1 to 9999; an impossible date or an out-of-range timestamp is an Error value. A test compares 313 timestamps across the whole range with Python's `datetime` under `ks run` and in native binaries.
- Add the `math` Core Library module, written in Koschei: `min`, `max`, `clamp`, `sign`, `abs`, `is_even`, `pow`, `gcd`, `min_float`, `max_float`, `abs_float` and `clamp_float`. A result outside signed 64 bits is an Error value (`abs` of the smallest Int, `pow` overflow), never a wrapped number. `ks run` and native binaries print the same output.
- Add JSON read access under `ks run`: `json_kind`, `json_has`, `json_get`, `json_at`, `json_text`, `json_int`, `json_float`, `json_bool`, `json_length`, `json_keys` and `json_items` read an opaque `Data` value from `parse_json`. They are pure and need no capability. A value of the wrong kind is a `KS3709` Error value and a missing member or index is `KS3710`; `json_int` refuses fractions and numbers outside `Int`. The checked-AST interpreter and the direct MIR runtime agree; native builds still refuse `Data` programs with `KS4004`. Both language guides gain a JSON section, and the MCP quick reference describes the functions.
- Sell one commercial license: 49 USD per developer. An organisation buys one license for each developer who uses Koschei commercially. The Team (249 USD) and Enterprise (999 USD) tiers are withdrawn; `LICENSE`, `LICENSE.tr.md`, `LICENSING.md` and `LICENSING.tr.md` say so.
- Add the `polar-bundle.yml` workflow: it builds the Polar download, installs and runs it, and signs it with a Sigstore build-provenance attestation. Customers verify it with `gh attestation verify`.
- Update the bundled release notes to 0.11.0.

## 0.10.1 — 2026-11-11

- Restore the modules, tests, tools and workflows removed on 2026-11-09: native realities, Koschei Universe, Strange, decoy and protected-source representations, the adversarial lab, maturity, reproducibility, release proof and the attestation and provenance chain. The `maturity`, `maturity-attest`, `foundation-export`, `build-compare`, `build-compare-verify`, `release-proof` and `uefi-boot` subcommands and the `ks-local-validate`, `ks-universe` and related console scripts are back. 0.10.0 on PyPI shipped without them.
- Restore the vision, roadmap and architecture documents removed in the same cleanup.
- Remove every Pi Network adapter, profile, server, page and test.
- Add `ks-mcp` (also `uvx koschei-lang`): an MCP server that lets an AI agent run Koschei programs under a capability policy fixed on its command line (`--allow-read`, `--allow-write`, `--allow-net`, `--allow-env`). A program that asks for more is rejected before it runs. See `docs/MCP_SERVER.md`.
- Add the browser playground served at koschei.dev/play, and publish to PyPI and the MCP Registry from GitHub Actions without stored tokens.

## Unreleased — Core Library v1

- Add `ServeCaps.reply_as(status, content_type, body)` under `ks run` and in native binaries, so a server can answer JSON or HTML: the reply carries the given `Content-Type` instead of `text/plain; charset=utf-8`. The content type follows `NetCaps.post`'s rule (1–256 printable ASCII characters, no surrounding space), so it cannot add a header; otherwise the client gets `500` and the call returns `KS3472`.

- End the program with the Error that `main` returns in every executor: `fn main()` may `return Error(...)` or pass a failure up with a bare `or return`, and the run prints `KOSCHEI RUNTIME ERROR: <message>` and exits 1. The direct MIR runtime and the checked-AST interpreter did so; the canonical MIR executor (most `ks run` programs) and native binaries stopped with a `KS3401` "capability type-integrity" violation instead, so `return Error("boom")` printed `boom` under `ks run` and `KS3401` from the binary.
- Refuse an `or return` that a function cannot return at check time: in a function without a return type it is `KS1304`, and a bare `or return` that passes an Error up from a function that does not return one is `KS1301`. Both used to pass the checker and stop the program at run time with `KS3401`.

- Add `NetCaps.post(url, content_type, body)` under `ks run` and in native binaries, with `get`'s origin, transport, response and failure rules (`docs/NET_V1.md`). The content type must be 1–256 printable ASCII characters with no surrounding space (`KSNET_CONTENT_TYPE`), so it cannot inject a header; the body is a `String` or `Bytes` of at most 1 MiB (`KSNET_REQUEST_BUDGET`); a `POST` follows no redirect. The checker now refuses a wrong argument count or type for `get` and `post` (`KS1301`) instead of leaving them to the runtime.
- Report a redirect whose `Location` is not a URL as `KS3402` in native binaries too: the broker used `net/http`'s client, which failed such a response with `EIO` before Koschei's redirect rules saw it.

- `DiskCaps.read` and `read_bytes` read regular files only: a FIFO, socket or device is refused with `Dosya okunamadı: düzenli dosya değil: PATH` before it is opened, under `ks run` and in native binaries. Reading a FIFO with no writer used to hang the program, and a Unix socket failed with `ENXIO` instead of being skipped by `secretscan` and `integrity`.
- Compile `Map<String, V>` in native binaries: literals, `get`, `set`, `keys`, `contains`, rendering, `==` and runtime type contracts, with the direct MIR executor's rules (insertion order, a replaced key keeps its position, entries compare in order). `ks build` refused every program that used a map.
- Add two example security tools under `examples/apps/`, tested under `ks run` and as native binaries: `secretscan` reports leaked credentials (private keys, AWS, GitHub, Slack, Stripe and Google keys) by kind, prefix and length without printing them, and `integrity` records SHA3-256 manifests of a directory and reports CHANGED, MISSING and NEW entries. Both may only read the directory they are given and have no network authority; both exit with status 1 when they find something. Neither lets an unchecked file pass: `secretscan` reports a file it cannot scan in full as `not scanned` and fails, and `integrity` refuses a file it cannot digest and a name that holds a newline.
- License Koschei Lang commercially under the Koschei Lang License 1.0 (`LICENSE`, Turkish `LICENSE.tr.md`), replacing the proprietary notice: personal, non-commercial use is free; commercial use needs a one-time, perpetual license that covers versions released within 12 months of purchase (Individual 49 USD, Team 249 USD, Enterprise 999 USD; `LICENSING.md`). Programs written in Koschei and binaries built from them belong to their authors. Earlier MIT-released revisions stay under MIT.
- Add `tools/polar_bundle_v1.py`, which builds the deterministic download sold on Polar (`dist/polar/koschei-lang-<version>.zip`) with the package, installer, license, customer README (`distribution/polar/`), guide, references and examples, and `tests/test_polar_bundle_v1.py`, which runs the bundled Koschei.
- Add the Koschei Core Library: library modules written in Koschei and shipped under `koschei/core_library/`, compiled by the same pipeline as user code instead of duplicated Python/Go host builtins.
- Add `text` (`is_empty`, `is_blank`, `starts_with`, `ends_with`, `strip_prefix`, `strip_suffix`, `before`, `after`, `count`, `replace`, `lines`, `words`) and generic `list` (`is_empty`, `first`, `last`, `concat`, `reverse`, `drop`, `slice`, `insert_at`, `remove_at`, `replace_at`).
- Resolve only registered library names; a project file with a library module's name fails closed with `KS1601` instead of shadowing.
- Reject Core Library modules in Module Lock v1 with an explicit `KS1902` reason.
- Add `ks-core-library` / `koschei.core-library/v1` to list library modules, digests and functions.
- Fix structural equality of `Option`/`Result`/enum values: runtime type evidence no longer takes part in `==`, so `[1].get(0) == Some(1)` and `Some(1) == list.first([1])` are `true`.
- Give `KS3501` Int overflow one text in every executor: the canonical MIR executor and the direct MIR runtime now use the interpreter's message instead of their own short and English variants.
- Make `INT_MIN % -1` an overflow Error in the canonical MIR executor, as it already was in the checked-AST interpreter.
- Render `Option`/`Result`/enum values as `Some(3)` / `None` in the direct MIR runtime instead of the host `EnumValue(...)` representation.
- Rebuild the MIR-Go conformance adapter (v2) on the canonical executor's rules, so `ks build` admits `List<T>`, String/List members, `for` loops, generic functions, imported modules, `or` forms and interpolation, and Core Library programs compile. See `docs/MIR_GO_CONFORMANCE_ADAPTER_V2.md`.
- Fix two v1 native divergences: Int overflow silently wrapped (`3037000500 * 3037000500` printed `-9223372036709301616`) and Floats used Go formatting (`3.0` printed `3`). Binaries now produce the same Error values and the same text as `ks run`.
- Enforce the 512 call-depth limit (`KS3105`) in binaries; structs, `Map`, capabilities, callback members and `to_int`/`to_float` still fail closed with `KS4004`.
- Run every sealed graph without a `MirAstFallback` on sealed MIR under `ks run`; the checked-AST interpreter now only serves graphs that still carry an AST boundary. Programs with member calls but no Option/Result/enum facts no longer get a second semantic authority (an Error inside a list literal stays an element, as in sealed MIR and binaries).
- Let `ks run` reach the language's 512 call-depth limit in every lane: programs stop with `KS3602`/`KS3105` instead of crashing with a Python `RecursionError` after roughly 100 nested calls.
- Add the kernel `sha3_256(text) -> String or Error`: the SHA3-256 digest of the text's UTF-8 bytes from the host's audited implementation (Python `hashlib`, Go `crypto/sha3`), bounded to 1 MiB of input, pure and capability-free. Koschei still implements no cryptographic primitive.
- Add the `secure` Core Library module (`hash`, `digest`, `zero_digest`, `is_digest`): self-describing `sha3-256:` digests with domain separation and length-prefixed fields. The stdlib catalog's `secure.hash` is now `supported`.
- Add `text.unique_sorted` for canonical sets of names.
- Port the Marvel guardians to Koschei as Core Library modules: `captain_marvel`, `hela`, `strange` and `wanda` return the same decisions, reasons and error causes as their Python guardians, and every decision fails closed on a record whose digest no longer matches its fields. Doctor Strange gets its first tests.
- Fix struct aliasing: a field assignment through a `let mut` copy changed every other holder of the same struct, including an immutable `let` binding, a List element and a function's caller. Field assignment now builds an updated copy in every executor.
- Compile non-generic structs with MIR-Go v2: literals, field reads, field assignment, rendering and `==` match `ks run`. Generic structs still fail closed with `KS4004`.
- Add the Titan value budget (`KS3502`): a String holds at most 16 MiB of UTF-8 and a List at most 1,048,576 items. String `+`, interpolation, `join`, `split`, `push` and `disk.read` produce a `KS3502` Error value instead of a larger value, at the same operation and with the same message in the checked-AST interpreter, the canonical MIR executor, the direct MIR runtime and MIR-Go binaries. See `docs/VALUE_BUDGET_V1.md`.
- Report host memory exhaustion under `ks run` as a `KS3502` runtime stop instead of a raw Python `MemoryError` traceback. Binaries still end with the Go runtime's fatal out-of-memory error.
- Return an Error value from `disk.read` when a file is not valid UTF-8. The host `UnicodeDecodeError` used to end the program, reported as a compiler error and impossible to catch with `or`.
- Add `KOSCHEI_SATISA_HAZIRLIK_V1.md`, the product readiness plan: gates G1–G9 with status, measurable closure conditions and who must close each one.
- Add the `xandar` and `morag` Core Library modules, written in Koschei: `xandar.check` refuses an artifact whose content digest appears in an advisory feed (version labels are never identities, and a malformed feed refuses everything); `morag.check` admits an artifact only within its support window or under a named maintainer's backport for exactly that digest, and refuses unknown or conflicting support.
- Let a local binding shadow a function of the same name in the checked-AST interpreter, as sealed MIR always did. The interpreter resolved the function first and crashed with a host `TypeError`, which kept `secure.hash` (it binds a local named `digest`) off that lane.
- Make `disk.write` atomic (Nidavellir): the text goes to a fresh file beside the target, reaches the disk with `fsync` and replaces the target in one `rename`. A failed or interrupted write now leaves the previous file instead of a truncated, partial one, and a hard link inside the disk scope can no longer redirect a write to a file outside it. Symlink refusal, directory errors and existing permissions are unchanged. See `docs/NIDAVELLIR_ALL_OR_NOTHING_V1.md`.
- Render structs as `P { x: 1, name: "a" }` in the direct MIR runtime. `ks run` printed the host representation `_StructValue(type_name='P', ...)` for programs that reached that lane.
- Add program input (readiness gate G1.2): `caps.input.allow(max_bytes)` gives an `InputCaps` whose `args()` returns the command-line arguments and whose `read_text()` reads standard input to its end, at most `max_bytes` bytes (a static literal up to 16 MiB, shown by `ks caps`). Non-UTF-8 input or arguments, an over-budget input and a failed read are Error values (`KS3430`–`KS3432`). `ks run app.ks a b` hands `a b` to the program; everything after `--` is the program's.
- Let `ks build` compile `main(caps: SystemCaps)` when the program uses only program input: the binary reads `os.Args` and `os.Stdin` and returns the same texts and Error values as `ks run`. Disk, network, environment and every other authority still fail closed with `KS4004`, now naming the native capability broker (G2) as the reason. See `docs/PROGRAM_INPUT_V1.md`.
- Render capability values as their type (`<SystemCaps>`, `<EnvCaps>`, …) in every executor. Printing a token printed the host object with its memory address. Comparing tokens with `==`/`!=` is now refused with `KS2407`, including structs that carry one.
- Add clock and random capabilities (readiness gate G3): `caps.clock.allow(resolution_ms)` gives `now_ms()` and `monotonic_ms()` rounded down to a static resolution; `caps.random.allow(max_bytes)` gives `hex(count)` and `below(bound)` from the operating system's secure source (Python `secrets`, Go `crypto/rand`) under a per-token byte budget (`KS3450`/`KS3451`). Both compile into native binaries. See `docs/CLOCK_RANDOM_V1.md`.
- Add the language guide in English and Turkish (`docs/guide/`): every program in it is run by the test suite and must print the documented output under `ks run` and, where the native backend admits it, from the binary.
- Generate `docs/reference/ERROR_CODES.md` (every diagnostic, both languages) and `docs/reference/CORE_LIBRARY.md` from their sources with `python -m koschei.reference_docs_v1 --write`; a test fails when either is stale.
- Add three end-to-end example applications under `examples/apps/` (`wordfreq`, `release_gate`, `keygen`), each tested under `ks run` and as a native binary.
- Give `String.to_int` one rule in every executor and compile it natively: trimmed text, an optional sign and ASCII digits, within signed 64 bits. The interpreter used Python's `int()`, which also accepted `1_000` and non-ASCII digits and returned values beyond Int.
- Add the stability policy proposed for 1.0 (`docs/STABILITY_V1.md`), the threat model with evidence per threat (`docs/THREAT_MODEL_V1.md`) and a measured benchmark dossier against Python, Go and Rust (`bench/compare/run_v1.py`, `docs/benchmarks/`).
- Add the buyer-facing `SALE_PACKAGE_V1.md` and the owner's action list `KOSCHEI_SAHIP_EYLEM_LISTESI_V1.md`.
- Make native builds byte-reproducible: `ks build` passes `-trimpath`, `-buildvcs=false` and an empty build id to Go. The temporary workspace path used to end up in the binary, so no two builds of the same source were identical.
- Add `install.sh`: installs Koschei into its own virtual environment and links `ks`.
- Add the `Bytes` type (readiness gate G1.3): `text.to_bytes()`, `length`, `hex`, `to_text`, `get`, `slice`, `+`, byte-wise comparison, `bytes_from_hex`, `sha3_256_bytes` and `secure.hash_bytes`; binary data from `InputCaps.read_bytes()`, `DiskCaps.read_bytes(path)` and `RandomCaps.bytes(count)`. A `Bytes` value holds at most 16 MiB. Every executor and MIR-Go binaries agree. See `docs/BYTES_V1.md`.
- Add the multi-request loopback server (readiness gate G4): `server.accept()` returns an `HttpRequest` (`method`, `path`, `header`, `body`, `body_bytes`) and `server.reply(status, body)` answers it. Knowhere: one request per connection, an unanswered request is closed with 500 (`KS3470`), nothing carries over. Sakaar: raw path and headers, no implicit parsing. Every budget is per request; protocol and budget failures are answered and the server keeps listening. `ks run` only; native builds refuse it with `KS4004`. See `docs/SERVE_KNOWHERE_V1.md`.
- Add the native capability broker (first step of readiness gate G2): binaries that read the disk or the environment run as a broker that holds the authority and a worker that runs the program with an empty environment under a seccomp filter (no file opens, sockets, exec, fork or file-system changes). Read-only disk and `env.get` answer exactly like `ks run`; disk writes and the network stay refused. linux/amd64. See `docs/NATIVE_BROKER_V1.md`.
- Let native binaries write and delete through the broker (second step of G2): `DiskCaps.write`, `write_file` and `delete` replace files atomically, keep the target's permission bits, refuse symlinks, directories, missing parents and the scope root, and give the same Error texts and the same resulting tree as `ks run`. The network stays refused.
- Let native binaries use the network through the broker (third step of G2), and give `NetCaps.get` one set of rules in every executor (`docs/NET_V1.md`): a strict URL grammar (no user information, no host-dependent parsing), Koschei follows redirects itself (five at most, never outside the origin), every final status is a `Response` instead of a host `HTTP Error` text, the body must be complete and UTF-8, failures are `API isteği başarısız: <CODE>: <url>`, proxies are chosen by one rule from the environment, and requests send `User-Agent: koschei/1` instead of the host's Python version. `Response` prints as `<Response>`.
- Let native binaries run the multi-request loopback server (G4) through the broker: the broker owns the listener and the pending connection and ports the effective request grammar, the budgets, the Knowhere rule and every Error text; clients read the same bytes from `ks run` and the binary. Under both, socket failures now name codes (`KS3411: listener failed: EADDRINUSE`) instead of host messages, header names must be tokens and `request.header()` folds ASCII letters only, and a bind's port must be ASCII digits with `::1` the only IPv6 loopback. A dropped server closes its listener and unanswered connection in the binary as under `ks run`, so a server opened anew each round of a loop keeps its bind.
- Confine the native worker with a seccomp allow list instead of a deny list: only the system calls the Go runtime and the program need (measured by tracing confined workers) pass; `clone` must create a thread, `kill`/`tgkill`/`prlimit64` may only reach the worker itself, `clone3` is `ENOSYS`, and every other call is `EPERM`. glibc's per-thread `rseq`, `set_robust_list` and `set_tid_address` are listed, so binaries that link it (cgo's resolver) no longer abort intermittently when glibc starts a thread.
- `text.lines` and `text.words` return `Result<List<String>, Error>`: a value with more pieces than one List may hold is an `Err` the caller handles with `or`, instead of a silently shortened list. `text.count`, `text.replace`, `text.before`, `text.after` and `secure.is_digest` also stay within the List budget, and prefix/suffix tests compare UTF-8 bytes.
- Make disk errors host-independent: they name the errno (`ENOENT: root/missing`) instead of the host's `[Errno 2] ...` text. `disk.read` no longer translates `\r\n` to `\n`, checks the 16 MiB budget before UTF-8, and a path containing NUL is outside the scope instead of crashing; `list` requires UTF-8 names and `env.get` a UTF-8 value.

## 0.10.0 — Language ergonomics

- Add checked `Int % Int` with interpreter/native parity, truncation-toward-zero semantics, zero-divisor handling, and compile-time Float rejection.
- Add `break` and `continue` for `for` and `while`, `KS1901` outside loops, labelled Go lowering where required, and explicit MIR control-flow edges without changing ordinary-loop fallback contracts.
- Add optional local annotations such as `let value: Int = 5` while keeping inference as the default.
- Add block-bodied exhaustive `match` arms with tail-expression values and function-level `return` behavior.
- Allow direct struct field mutation only through `let mut` bindings; keep immutable bindings and nested field assignment closed with `KS3201`.
- Repair the `List<T>.get()` runtime ABI so valid indices return `Some(value)` and invalid indices return `None()` in both interpreter and native binaries, closing generic `Option<T>` return failures.
- Add stable localized parser diagnostic families `KS1001`–`KS1005` and loop/field diagnostics `KS1901` / `KS3201`.
- Add a ten-task `bench/ceremony/` corpus with equivalent Koschei, Python, and Go programs plus report-only CI measurement of `KS/Python` and `KS/Go` source-line ratios.
- Keep the release intentionally free of native-parser migration, Data ABI expansion, new budget infrastructure, lambdas, traits, `impl`, labelled loop control, concurrency, and region-memory work.

## Unreleased — V5 foundation

- Reject duplicate top-level declarations before interpreter/native backends.
- Require every path of a value-returning function to return.
- Reject values returned from ordinary `Void` functions.
- Detect statements unreachable after unconditional return flow.
- Add an explicit binary-entrypoint contract (`KS1801`).
- Add a zero-dependency LSP with diagnostics, formatting, hover, definitions,
  symbols and completion.
- Expose the language server through `ks lsp` and `python -m koschei lsp` while
  retaining `ks-lsp` as a compatibility alias.
- Upgrade the official VS Code extension from save-time checks to live LSP.
- Add immutable structural type nodes for named, generic, union and unknown types.
- Add the first Typed HIR lowering pass with `List<T>` / `Map<String, V>` literal
  inference, `for` element propagation and `Option` / `Result` narrowing.
- Reject collection operations that are unsafe for any possible union member with
  `KS1306` before interpreter or native code generation.
- Expose `List<T>` and `Map<String, V>` as source-level contracts in parameters,
  returns, struct fields, enum payloads and module APIs.
- Enforce typed collection arguments and return values in Typed HIR while keeping
  raw v0.9 `List` / `Map` annotations as compatibility wildcards.
- Prevent capabilities from being hidden inside typed collections, `Option`,
  `Result`, structs or enum payloads.
- Keep live LSP diagnostics, interpreter checks and native builds on the same
  typed-collection contract.
- Make the defensive interpreter runtime recursively enforce `List<T>` and
  `Map<String, V>` contracts, including nested collections.
- Separate ordinary runtime type-contract mismatches (`KS3106`) from genuine
  capability type-integrity violations (`KS3401`).
- Define `Int / Int` as checked integer division truncated toward zero and keep
  interpreter/native behavior identical; `Float / Float` remains floating-point.
- Add declared generic functions such as `fn identity<T>(value: T) -> T`, with
  call-site inference, nested substitution and cross-module contracts.
- Keep generic inference identical across CLI checks, live LSP diagnostics,
  interpreter runtime checks and native Go builds; ambiguous inference fails with
  bilingual `KS1307` instead of falling back to a dynamic type.
- Keep capability-bearing generic substitutions closed until effect generics are
  explicit, preventing authority from being hidden behind an unconstrained `T`.
- Add user-defined generic structs and enums with constructor inference, field
  substitution, exhaustive-match payload typing, module contracts and native parity.
- Reject raw or ambiguous aggregate generics with `KS1307`; keep Map keys concretely
  String and prevent capability values from binding to aggregate type parameters.
- Preserve inferred aggregate arguments in the defensive interpreter runtime while
  the legacy semantic bridge receives an explicitly erased post-Typed-HIR view.
- Lower every fully checked module graph into a versioned, sealed `MirGraph` and
  require it for `run`, `build`, and `emit-go`.
- Fingerprint the full immutable AST, imports, function/aggregate contracts, and
  Typed HIR expression types; reject stale or forged backend input with `KS5002`.
- Add `ks mir` plus MIR version/fingerprint fields to JSON check output, while
  keeping the current AST-carrying adapter boundary explicit until normalized MIR.
- Upgrade to MIR schema 2 with typed normalized values, bindings, stores,
  unary/binary operations, calls, explicit basic blocks, and branch/jump/return
  terminators.
- Represent unsupported constructs as visible `ast_fallback` instructions; validate
  block targets and temporary definitions, and include the CFG in the integrity seal.
- Infer direct and transitive capability effects across local call graphs, including
  recursion, and seal deterministic `calls` / `effects` contracts into each MIR
  function.
- Upgrade to MIR schema 3 with deterministic static resource summaries for basic
  blocks, instructions, AST fallbacks, backward edges, and direct self-recursion.
- Include resource summaries in the fingerprint and independently re-derive them
  during seal validation, so forged or stale metadata fails closed with `KS5002`.
- Add fail-closed interpreter runtime budgets to `ks run`: a secure default step
  meter (`KS3601`) plus a user-selectable call-depth ceiling (`KS3602`).
- Count every statement and expression evaluation so empty infinite loops cannot
  evade fuel; keep the existing 512-frame language ceiling as a hard maximum.

The V5 design principle is: **security beyond ambient-authority languages and a
writing experience simpler than Python without hiding dangerous effects.**
