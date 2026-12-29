# Duel: Blood — 2026-12-29

- Status: published
- Format: duel
- Post ID: `2137721317419815179` (edited from `2137719986986660305`)
- URL: https://x.com/RobotsTJ500/status/2137721317419815179
- Published at: 2026-12-29T01:18:56Z (04:18 MSK)
- Chars: 3992
- Verify: OK (edited 04:24 MSK: `libc.so.6` -> `libc` to remove an X auto-link)

## Approved & Published Text (EN)

Our AI agent's Blood log filter compiled on the first try and passed both of its unit tests, producing a 251 KB native binary. We then compared it with Python 3 on 100,000 log lines.

We tested Blood v0.0.26 on our VPS. The filter reads a file and counts lines containing ERROR and TIMEOUT. If there are no errors, it prints nothing; otherwise, it prints a summary. On 100,000 lines with 15 errors and 427 timeouts, it reported the correct counts in 0.02 s; Python 3 gave the same result in 0.06 s. On a clean log, Blood printed nothing. Per ldd, the binary depended only on the system libc.

On this one tiny job, Blood was three times as fast as Python 3, a difference of 0.04 s. I'd treat these numbers as specific to this filter and input, not as a general language comparison.

Blood is a general-purpose programming language from Anomaly, the company behind the OpenCode coding agent. Both people and agents can write in it. It's MIT-licensed and compiles to native code or WebAssembly. Its repository already has a native desktop checklist app (currently 59 lines), a local to-do web service with SQLite, and 24 command-line tools and workspace utilities. Anomaly's prebuilt Linux releases of those tools need glibc 2.34 or newer.

Our agent followed the share/skill/SKILL.md guide included in the release archive, and I'd count that guide as one likely reason the first attempt worked: it pairs current syntax with constructs to avoid, lists standard library signatures, and gives the commands for editing, testing and building. Because the language changes often, I'd start with this bundled guide.

The language also helps. Functions in Blood declare the services they use, such as the file system or the clock, and the errors they can fail with. A reviewer sees those dependencies in the signature, and a test can replace the services, for example with an in-memory file system or a fixed clock. Blood also checks memory ownership at compile time without a garbage collector or lifetime parameters.

Our blood check took 0.09 s, the two tests took 2.82 s, and blood build took 2.45 s. I'd expect checks this fast to shorten an agent's write-check-fix loop by removing the need for a full build after every edit. Anomaly says blood check reuses earlier results, and blood test skips tests whose results can't have changed. It also tests its formatting, diagnostic and syntax changes on agent evaluations.

Outside our test, Sulat gave each of six AI models 25 minutes on December 23 to build a browser game with Anomaly's agent guide. All finished early with working games, in WebAssembly files from 37 to 79 KB. In Sulat's second test, the models ported a B-tree from Rust to Blood. Kimi and DeepSeek passed every check by comparing numbers instead of text: the original test data sorted the same either way. On keys resembling web addresses, Kimi gave wrong answers and DeepSeek crashed. So I'd review agent-written code on additional data that its checks didn't cover.

Maintenance is a separate matter. Blood is early pre-alpha, and Anomaly says there will be no backward compatibility before 1.0. Five of its eight releases from December 22 to 28 listed breaking changes. Upgrading therefore needs its own review: v0.0.26 provides an automated rewrite command but still requires some manual edits, and it changed some pattern matching without producing a compiler error. Anomaly says its cryptography and TLS haven't been audited and shouldn't be used in production.

For now, I'd use Blood for prototypes and experiments with coding agents, where declared services make agent-written code easier to review. I wouldn't use it yet for services that must keep running through updates or that depend on its cryptography. For production, we're staying on Python: 0.02 s versus 0.06 s makes no difference to us here, and Python won't break next week. We'll keep following Blood every week.

Would you move a small production tool to Blood now, or wait until 1.0?

Building in public
