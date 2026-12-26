<h1 align="center">rattle-html</h1>

<p align="center">
  <b>HTML for <a href="https://github.com/anthropics/rattle">Rattle</a> that is escaped as you build it.</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/status-planned-lightgrey" alt="Status: planned">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue" alt="License: MIT"></a>
</p>

<p align="center">
  <a href="#an-example">Example</a> · <a href="#what-it-will-do">What it will do</a> · <a href="#until-it-is-here">Until it is here</a> · <a href="https://github.com/jtrefry/rattle-framework">The whole family</a>
</p>

Text becomes markup in one place, and it is always escaped there. So a name such as `<script>` shows up on the page as text, and nobody has to remember to make it safe.

**This library is planned. There is no code here to use yet.** [Until it is here](#until-it-is-here) says what to use today.

**Building an app?** Start one level up, where more is done for you: [rattle-web](https://github.com/jtrefry/rattle-web) for websites and web apps, or [rattle-tiny-api](https://github.com/jtrefry/rattle-tiny-api) for JSON APIs. They are frameworks for building with AI, where the compiler checks the work, and this library will be one of the parts that you can add.

## An example

```rust
use html::Html;

/// `name` can hold anything. `<script>` in it becomes text.
pub fn greeting(name: &str) -> Html {
    let mut page = Html::new();
    page.doctype().element("html", &[("lang", "en")], |html| {
        html.element("head", &[], |head| {
            head.element_text("title", &[], "Hello");
        });
        html.element("body", &[], |body| {
            body.element_text("h1", &[], &format!("Hello, {name}!"));
        });
    });
    page
}
```

`Html::trusted` is the one way to add markup as it is. Search for that name to see every place that does it.

This comes from a trial of the design, where it was built and proved never to panic. Names may still change before the first release.

## What it will do

| Part | What for |
|---|---|
| `element`, `element_text`, `void` | Elements, with their attributes escaped too |
| `text`, `number` | Text and numbers |
| `append` | One piece of a page inside another. A component is a function that returns `Html` |
| `Html::trusted` | Markup that you vouch for |

## Until it is here

`Html` is in [rattle-web](https://github.com/jtrefry/rattle-web) today. It moves here so that an email can use it without a web server.

[What you can use today](https://github.com/jtrefry/rattle-framework/blob/main/docs/features.md) lists every feature of the family and where it is.

## See the family in a live game

[![A hiker on a forest path at a coiled golden rattlesnake, with a red ring that shows how far it can bite.](https://raw.githubusercontent.com/jtrefry/rattle-trail/main/docs/images/trail.jpg)](https://rattletrail.com)

**[Play Rattle Trail now](https://rattletrail.com)**, free in your browser. It is a multiplayer 3D game, and the showcase for the whole family. Its pages are built with the `Html` type that moves here. The [game's code](https://github.com/jtrefry/rattle-trail) is open too.

## Read this first

- **Rattle is a research preview.** Anthropic says it is not security audited and should not be used in production. The same will go for this library.
- **Rattle builds on x86-64 Linux.**
- **There is no release date.** [The plan](https://github.com/jtrefry/rattle-framework/blob/main/docs/plan.md) has the order of work.

## The family

This library is one of many small ones, each with one job, so that an app carries only what it uses. It will be built on Rattle's standard library only. [rattle-framework](https://github.com/jtrefry/rattle-framework) has [the goals](https://github.com/jtrefry/rattle-framework/blob/main/docs/goals.md), and [how the libraries fit together](https://github.com/jtrefry/rattle-framework/blob/main/docs/dependencies.md).

To work on this library, start with [AGENTS.md](AGENTS.md).

MIT License. See [LICENSE](LICENSE). An independent project, not affiliated with Anthropic.
