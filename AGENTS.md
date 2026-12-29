# Agent notes

- **Before you change anything, read the [framework goals](https://github.com/jtrefry/rattle-framework/blob/main/docs/goals.md) and [how the libraries fit together](https://github.com/jtrefry/rattle-framework/blob/main/docs/dependencies.md).** If a change works against them, stop and raise it.
- Follow the [rules for every library](https://github.com/jtrefry/rattle-framework/blob/main/AGENTS.md).
- Its one job: markup that is escaped by construction. Anything else belongs in another library.
- It may be built on Rattle's standard library only, and nothing else.
- Text from a request must never become markup, a script, or a link that runs one. Every new way in needs a test that tries.
- It knows nothing of requests or responses, so an email can use it. `rattle-framework-web` sends it as a page.
- **Escaping is proved.** What `text`, `escape_text` and `escape_attribute` write is `specs.escaped` of the text. A new function that writes text uses one of them, and its contract says the same.
- `README.md` shows `examples/greeting.rt`. CI fails if they differ.
- A change is done when `bazel test //...` passes on Linux.
