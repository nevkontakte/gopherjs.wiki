Note: this is a draft proposal / experiment. If all goes well, it may become an official GopherJS proposal, but it isn't yet.

# Proposal draft

Motivation: https://github.com/gopherjs/gopherjs/issues/693.

  - OS interaction and syscalls are mainly supported via upstream wasm shims over Node APIs.
    - Optional: fallback to the `node_syscall` extension for other calls, if the extension is loaded.
  - All standard library packages are built with GOOS=js GOARCH=wasm to maximize code reuse with upstream.
  - All user code is built with GOOS=js GOARCH=ecmascript.
  - Build tag gopherjs is always set.

# Pros

  - Wasm runtime has a lot of similarity to GopherJS, we can reuse more upstream code.
  - Build results are independent from the host OS. Users can use build code with gopherjs under Linux, Windows or OS X and get the same results (this also improves support experience).
  - No need to build a C++ extension to do File I/O on NodeJS.

# Cons

  - This can be considered a breaking change: build tags change, some syscalls may cease to work.

# Open questions

  - How do we version the change? If we are to go to 2.x, we'll have to update all import paths.
  - What do we do with the node_syscall extension?
    - Deprecate and delete it?
    - Use it as a fallback for syscalls that wasm doesn't support?
    - Enable it with build tags or by default?
  - Do we want to support old GOOS/GOARCH combinations?

# Experiment checklist

Code: https://github.com/nevkontakte/gopherjs/tree/syscall2

  - [x] PoC: All standard library tests pass with `js/wasm` build tags.
  - [x] Evaluate existing standard library overlays or skipped tests that can be removed.
    - `net`, `net/http`, `os`, `syscall` and `syscall/js` packages now pass tests. Can probably do with more packages.
  - ~[ ] `net`: Enable fake networking in tests only.~
    - Fake network supports localhost connections, so that may be useful. Documented that instead of removing.
  - [x] `net/http`: backport `XMLHttpRequest` transport. Allow disabling unneeded transports at build time. Make sure DCE works correctly.
    - `XMLHttpRequest` is used as a fallback if Fetch API is not available. 
    - We drop our own implementation of Fetch API transport in favor of the one from standard library.
    - There is a potential to reduce generated code size if we disable fallbacks to the default roudtripper, but that violates the contract. We can investigate this later.
  - [ ] Check fallbacks in the browser (for file operations in particular).
  - [ ] Check if callback-based call stacks can be improved.
  - [ ] Test builds under Windows.
  - [ ] Set correct build tags for stdlib and user code.
  - [ ] Cleanup unnecessary package tweaks in the build system.
  - [ ] Cleanup FIXMEs.
  - [ ] Cleanup TestNativesDontImportExtraPackages.
  - [ ] Set up stdlib tests under old and new GOOS/GOARCH.
  - [ ] Make a comprehensive list of things that are fixed or broken by the change.
  - [ ] Filter runtime stack trace up to goroutine scheduler.
