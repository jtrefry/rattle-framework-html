# Agent notes

- **Before you change anything, read the [framework goals](https://github.com/jtrefry/rattle-framework/blob/main/docs/goals.md) and [how the libraries fit together](https://github.com/jtrefry/rattle-framework/blob/main/docs/dependencies.md).** If a change works against them, stop and raise it.
- Follow the [rules for every library](https://github.com/jtrefry/rattle-framework/blob/main/AGENTS.md).
- Its one job: markup that is escaped by construction. Anything else belongs in another library.
- It may be built on Rattle's standard library only, and nothing else.
- Text from a request must never become markup, a script, or a link that runs one. Every new way in needs a test that tries.
- It knows nothing of requests or responses, so an email can use it. `rattle-framework-web` sends it as a page.
- **What is written is proved.** The contract of every public function says which bytes it adds, in the words of `specs/Lib.antt`. Text is `specs.escaped` of the text. A new function needs such a contract too. `specs/Lib.antt` has its own lists of void elements, of attributes with a URL and of safe schemes, so that a mistake in the lists of `src/html.rt` doesn't build. Change both.
- Every function is `#[total]`, so the compiler proves that it returns. `#![total]` in `src/lib.rt` says so for all of them, and five functions in `src/html.rt` say it again. Keep those: Couplet 0.8.0, which checks the contracts for maraca.dev, finds the mark only on the function itself.
- `README.md` shows `examples/greeting.rt`. CI fails if they differ.
- A change is done when `bazel test //...` passes on Linux.
