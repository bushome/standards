# Development standards

These are the rules that every project in this collection is held to: the AsaApi and AseApi forks, the
AsaApiLoader fork, the ASA-Plugins and ASE-Plugins forks, the in-house server plugins, and the tools and
services. They describe how code is reviewed and tested, the C++ rules it must follow, and what users can
rely on between releases.

**Status (15 December 2026):** the review, testing and release rules apply to everything published. The C++
resource-ownership rules (section 3) were adopted on 10 December 2026. They apply to all new code, and
existing code is brought in line as each project is migrated. The in-house server plugins were migrated
between 10 and 14 December 2026. Not yet migrated: the ASA-Plugins and ASE-Plugins forks (ArkShop,
Permissions and the other upstream plugins).

---

## 1. How changes are made and reviewed

- **AI-assisted, human-owned.** Code reviews and changes are done with the help of AI models (currently Claude
  Opus 5.5 and GPT 6.2 Sol). Every change is read, understood and approved by the maintainer before it is
  merged. A model's output is never merged unreviewed.
- **Reviews follow a written checklist.** Plugin reviews use a fixed review prompt that checks code against
  the facts of the server API (what it catches and what it doesn't, threading, hot reload, native layouts)
  and against the rules in this document. Findings that contradict a premise are reported as such, not
  silently worked around.
- **Reproduce first.** A fix for a crash or wrong behaviour is reproduced on the unmodified build first, then
  the same steps are run on the fixed build. A finding that can't be reproduced is withdrawn until someone
  reproduces it.
- **Every change is documented.** The API and upstream-plugin forks keep one page per change under
  `docs/changes`: the problem, the change, compatibility notes and test results. Credit goes to the
  contributor who found or fixed it.

## 2. How changes are tested

1. **Test server.** Every build runs first on a separate test server that carries the live cluster's full
   mod list and plugin set. Test-only plugins and probes stay there.
2. **Crash detection.** A crash is counted by a new crash-stack file, not by the process exit code (the game's
   crash handler can exit with code 0).
3. **Measurements.** Performance claims come from named benchmarks, run either stand-alone against real data
   or in game with a test plugin. Each result says what it measures.
4. **Live.** After the test server, the build runs on the maintainer's live production clusters (ASA and
   ASE) under real player load, before and after release.
5. **Stand-alone logic tests.** Plugin logic lives in a game-free header with its own test program that runs
   without the game or Windows. A `--shipped` run checks the configs that actually ship.
6. **Coverage is stated.** Each fork's `TESTING.md` lists the game and API builds, every plugin on the test
   and live servers with its version, the results for each change, and what is **not** covered.

7. **Dependency failure-mode release gate.** For each external dependency used by a changed feature, test
   unavailable at boot, lost while running, and restored without restarting the game server. Check refusal
   of unsafe writes, state preservation, successful writes after recovery, administrator notifications and
   shutdown/unload during the outage. Where applicable, test table/schema unavailability separately from
   connection loss. Use isolated test dependencies rather than disrupting production services. Record results,
   builds, environment and any blocked or not-applicable cases; relevant failure and recovery checks must
   pass before release.

## 3. C++ rules: resource ownership (RAII)

**Ownership**
- Every resource has exactly one owning object, and that object's destructor releases it. No `delete`,
  `unlock`, `close` or `free` calls in normal code paths.
- Heap objects: `std::unique_ptr` / `std::make_unique` by default; `std::shared_ptr` only for genuinely
  shared ownership. No owning raw `new`/`delete`, no `new[]`. Raw pointers and references never own.
- Locks only through `std::lock_guard`, `std::scoped_lock` or `std::unique_lock`, never `mutex.lock()` /
  `unlock()` directly. No lock is held while calling into the game or another plugin.
- C library and OS handles (database connections, result sets, statements, files, Windows handles, loaded
  modules) are held by `std::unique_ptr` with a custom deleter or by a small move-only wrapper.
- Threads are `std::jthread` with a stop token, never detached. No `std::async`.
- Registrations with the server API (hooks, timer and tick callbacks, console, RCON and chat commands) are
  resources too: each one is held by a move-only guard whose destructor removes it. Plugins carry the
  shared guard headers (`PluginGuards.h`, plus `MysqlGuards.h` when MariaDB is linked) as copies in their
  own source tree, so a clone builds with nothing else.
- Destructors never throw.

**Plugin lifetime and hot reload**
- New plugins keep their state in a single object. `Plugin_Init` builds it locally and publishes it only
  when everything succeeded, so a failure part way releases what was already acquired. `Plugin_Unload`
  destroys it.
- Teardown order follows member order: registrations are removed first, threads are stopped and joined
  next, connections are closed last.
- Anything whose destructor does real work (stops a thread, takes a lock, closes a connection, removes a
  registration, frees game memory) is released in `Plugin_Unload`, never left to static destruction, which
  runs under the Windows loader lock.
- Once `Plugin_Unload` returns, no plugin code runs again: no thread, timer, callback or pending database
  call is left alive.
- `PreventUnloading` is used only as a documented decision, with the reason in the README. Without it,
  hot reload must be clean.

**Hooks, callbacks and threads**
- Every hook install is checked. If one fails, the hooks already installed are removed and the failure is
  logged.
- Lambdas passed to threads, timers or stored callbacks capture by value.
- A pointer is published to other code only after its owner holds it.
- Hooks that can run off the game thread check the thread before touching plugin state.
- Raw native offsets or vtable slots are used only behind a build check (PDB GUID or `static_assert`) and
  only where the API headers don't cover them.

**Exceptions**
- The server API catches exceptions from `Plugin_Init` and from command, timer and tick callbacks, but
  **not** from hook detours: one escaping a detour crashes the server. So every hook detour catches
  everything, logs, falls back to safe behaviour (refusing the action where a permission check is involved)
  and calls the original function exactly once on every path. Thread functions and callbacks catch their
  own exceptions too.
- `Plugin_Unload` is safe to call after a failed or partial `Plugin_Init`.

**Game objects**
- The game owns its objects. Plugins never delete or free them, and never keep a pointer to one past the
  current call: they keep a weak pointer or an ID (EOS ID on ASA, SteamID64 on ASE, tribe ID) and look the
  object up again.

**Databases**
- No synchronous database queries on the game thread inside hooks or login paths.
- Every connection sets connect and read timeouts. One connection per thread.
- A database outage degrades the feature; it never stops the server.

**External dependency resilience**
- **Startup and runtime outage:** A missing or unreachable external dependency (database, HTTP service,
  authentication endpoint or optional integration) must not block or crash the game server. Keep unrelated
  functionality available where safe; register only valid functionality and distinguish degraded from ready.
- **Automatic recovery:** Retry transient failures on a cancellable worker, with bounded connection/read/write
  timeouts and bounded retry delay (backoff where appropriate). Never wait or retry synchronously on a game
  thread. Verify required queries/schema and successful state synchronization, not merely a connected socket,
  before declaring recovery. Keep shutdown and unload safe even during an outage.
- **Data integrity:** Preserve the last known good snapshot where appropriate; an unavailable dependency is
  not an empty result. Refuse operations that require unavailable state, especially permission grants,
  payments, inventory changes and other irreversible writes. Do not report success until the operation is
  confirmed. Use transactions, idempotency or explicit compensation as appropriate; reconcile ambiguous
  outcomes rather than blindly retrying a write.
- **Visibility:** Log entry into and recovery from a degraded state, with an actionable reason. Return clear
  failure messages to affected commands and notify administrators in game when relevant. Rate-limit repeated
  notices, avoid leaking secrets, and notify again on a new outage.
- **Recovery contract:** Document what remains functional, what is refused, how retry/recovery works and when
  administrator intervention is necessary. A permanent configuration or schema error must be distinguishable
  from a transient outage.

## 4. In-house plugin conventions

- **ASA and ASE together.** Each plugin ships an ASA and an ASE version where the game allows it. The logic
  header, tests and configs are identical on both sides; only the game-facing code differs.
- **Config.** `config.json` allows comments, and every plugin ships `config.commented.json` with the same
  values and an explanation of each setting. A bad config is logged and never stops the plugin loading.
- **Reload.** Every plugin has a `<Name>.Reload` command (RCON and admin console). A broken file keeps the
  old settings and reports the error.
- **Other plugins.** Calls into ArkShop or Permissions are resolved at run time, so a missing plugin is
  logged instead of breaking the load. Permission checks fail closed (refuse) if Permissions is missing.
- **Clean releases.** Temporary probes, test commands, debug logging and other investigation code are
  removed once a feature is validated in the field. Stand-alone regression tests stay in the repository
  and out of the release zip.
- **Docs.** Each plugin's README covers install, every setting, commands, troubleshooting, tests and files.

## 5. What the API forks promise

- **Plugin compatibility.** The reported API versions stay **2.11** (AsaApi) and **3.56** (AseApi), so
  existing plugins' `MinApiVersion` checks keep working. Breaking header changes are called out in the
  release notes and on the change page, with what needs rebuilding.
- **Official-API compatibility (ASE).** Plugins built against the AseApi forks also load on the official
  AseApi.
- **Fail safe.** A missing or broken API config, a missing messaging target or a function missing from the
  server build is logged; it does not stop the server.
- **Known limitation.** The bundled spdlog 0.16.2 and fmt 4.1.0 can't be updated without rebuilding every
  plugin at once, so they stay as they are. Plugins don't replace or add another spdlog. The project's own
  code and its other dependencies are kept current.

## 6. Licensing

- Own code is MIT. Forks keep their original copyright and license.
- Every plugin ships `THIRD-PARTY-NOTICES.md` listing what is compiled into its DLL. When MariaDB
  Connector/C (LGPL-2.1) is statically linked, its license, a source link at the exact version and
  relinking instructions ship with it.

## 7. Building from source

See [BUILDING.md](BUILDING.md) for the recommended workspace layout, the folder names some repositories
depend on, an optional shared API checkout for the in-house plugins, and the build order.

## 8. Reporting problems

- Bugs: open an issue on the project's GitHub repository, or post in the project's help forum on the Fire
  Fly Gaming Solutions Discord.
- Security issues: please don't post them publicly. Use the private reporting steps in the repository's
  `SECURITY.md` where it has one (the API and upstream-plugin forks), or contact the maintainer privately on
  Discord.
