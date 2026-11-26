# Chromium Canary Submission — Antony Thaikadavil (@antonyth18)

## 1. Loom Walkthrough Video
* **Video URL:** [Watch Walkthrough](https://youtu.be/WY9GrcpO1Ng)
  *(Link sharing set to "Anyone with the link can view")*
* **Note:** The video runs approximately 9 minutes rather than 5. The Part 3
  architecture explanation took longer than the allotted two minutes.

## 2. Build Info
* **Chromium Commit ID (`git rev-parse HEAD`):** `8270871f0bba44744e40c30f02627571258e31b3`
* **Target Built:** `chrome`
* **Build machine:** GCE e2-standard-8 (8 vCPU, 32 GB RAM, 250 GB disk), Ubuntu 24.04 LTS.
  My own laptop is an 8 GB M2 MacBook Air with ~29 GB free disk, below the stated
  minimum on both counts, so I built on a cloud VM. Full build took ~10 hours;
  incremental `.cc` rebuilds run in 40–60 seconds.
* **Runtime note:** This GCE kernel trips Chromium's seccomp filter on a `madvise`
  syscall during preload scanning, crashing the renderer on any page load. This
  reproduces on a clean build with no flags and is unrelated to my changes. The demo
  therefore launches with `--disable-seccomp-filter-sandbox`, which disables only the
  syscall filter. Process isolation and the namespace sandbox remain intact.
  `--no-sandbox` and `--single-process` were not used.

## 3. Architecture Notes

* **Feature A (`X-Candidate-Canary` Header):** The switch `--inject-candidate-id` is
  registered as `kInjectCandidateId` in `content/public/common/content_switches.{h,cc}`.
  Two throttles add the header: a browser-process throttle in
  `chrome/browser/chrome_content_browser_client.cc` covering navigations, and a
  renderer-process throttle in `chrome/renderer/url_loader_throttle_provider_impl.cc`
  covering subresources. No throttle runs in the Network Service — a sub-agent search of
  `services/network` found no throttle implementations there; throttles sit in front of
  it. The browser-side throttle reads the value directly from
  `base::CommandLine::ForCurrentProcess()`. The renderer is a separate OS process whose
  command line is built at launch by `RenderProcessHostImpl::PropagateBrowserCommandLineToRenderer`,
  which calls `CopySwitchesFrom` against the `kSwitchNames` allowlist — a switch absent
  from that array is never copied, so adding `kInjectCandidateId` to it is what makes the
  value reach the renderer. Neither throttle is constructed when the switch is absent or
  empty, so no header is added.

  One issue worth recording: the renderer throttle initially hit
  `NOTREACHED: Throttle added cors unsafe header` at `throttling_url_loader.cc:60`.
  Chromium prevents renderers from adding non-CORS-safelisted headers, since a compromised
  renderer could use that to bypass preflight. The fix was to use
  `ResourceRequest::cors_exempt_headers` and register the header name in
  `cors_exempt_header_list` via `SystemNetworkContextManager::ConfigureDefaultNetworkContextParams`.
  Navigations never triggered this because `NavigationURLLoaderImpl` passes
  `cors_exempt_header_list=std::nullopt` and the check exits early.

  Known limitation: a CORS-exempt custom header is sent to every origin without preflight,
  so every site the browser contacts receives the candidate ID. A production build would
  restrict this to specific hosts in `WillStartRequest`.

* **Feature B (`[CANARY_ACK]` Console Hook):** The assignment pointed at
  `third_party/blink/renderer/core/frame/console.cc`, which no longer exists in Chromium
  160. A sub-agent traced the live path: V8's console builtin reaches Blink through
  `MainThreadDebugger::consoleAPIMessage`
  (`third_party/blink/renderer/core/inspector/main_thread_debugger.cc`), which runs in the
  Blink renderer process and fires whether or not DevTools is attached. The hook checks
  that the level is `kWarning` and the message equals `canary-ping` exactly, then emits
  `LOG(WARNING)` with `base::TimeTicks::Now()`. An earlier attempt hooked
  `ConsoleMessageStorage::AddConsoleMessage`, which never fired — that storage serves the
  inspector's message buffer and is not on the path JavaScript console calls take.
  Known gap: calls from workers and threaded worklets route through
  `WorkerThreadDebugger::consoleAPIMessage` and are not covered.

## 4. AI Agent Workflow
* **AI Tool & Model Used:** Claude Code (Opus 5.5), running on the build VM.
* **How I Used Sub-Agents:** I defined two read-only research agents in `.claude/agents/`
  with `Read`, `Grep` and `Glob` only and no write access, so research could not silently
  turn into code changes. `ipc-flag-search` traced switch declaration in
  `content_switches.cc`, the `kSwitchNames`/`CopySwitchesFrom` propagation path in
  `render_process_host_impl.cc`, and where `URLLoaderThrottle`s are created and which
  process each runs in — it was this agent that established that no throttles run in the
  Network Service, which decided the architecture. `blink-search` traced the `console.warn`
  path from V8 into Blink and read the `core/DEPS` include rules to confirm
  `base/logging.h` and `base/time/time.h` were permitted; it also caught that my hook was
  relying on transitive includes rather than declaring its own. Both agents returned file
  paths and line numbers only, which the main session then used to write the `.cc` edits.
  When the renderer throttle crashed on the CORS check, I had an agent investigate and cost
  out the fix before writing anything, then chose the `cors_exempt_headers` route over
  dropping the renderer throttle, because keeping it preserves the cross-process switch
  propagation the assignment asks about.
