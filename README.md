<p align="center">
  <img src="docs/brand/banner.jpg" width="100%" alt="rattle-html: HTML, escaped as you build it. Raw markup takes a named call. The picture is of Rainbowfall, a green rattlesnake by a waterfall with a rainbow.">
</p>

<h1 align="center">rattle-html</h1>

<p align="center">
  <b>HTML for <a href="https://github.com/anthropics/rattle">Rattle</a> that is escaped as you build it.</b>
</p>

<p align="center">
  <a href="https://github.com/jtrefry/rattle-html/actions/workflows/test.yml"><img src="https://github.com/jtrefry/rattle-html/actions/workflows/test.yml/badge.svg?branch=main" alt="Tests"></a>
  <img src="https://img.shields.io/badge/never_panics-proved-12a071" alt="Never panics: proved">
  <img src="https://img.shields.io/badge/status-research_preview-orange" alt="Status: research preview">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue" alt="License: MIT"></a>
</p>

<p align="center">
  <a href="#an-example">Example</a> · <a href="#what-is-in-it">What is in it</a> · <a href="#what-it-keeps-out">What it keeps out</a> · <a href="#use-it-in-your-app">Use it</a> · <a href="https://github.com/jtrefry/rattle-framework">The whole family</a>
</p>

Text becomes markup in one place, and it is always escaped there. So a name such as `<script>` shows up on the page as text, and nobody has to remember to make it safe.

**Building an app?** Start one level up, where more is done for you: [rattle-web](https://github.com/jtrefry/rattle-web) for websites and web apps, or [rattle-tiny-api](https://github.com/jtrefry/rattle-tiny-api) for JSON APIs. They are frameworks for building with AI, where the compiler checks the work, and this library is one of their parts. Use it directly for something of your own, such as an email.

## An example

```rust
#![dialect(Rust)]
#![never_panics]

use std::io::{stdout, Write};

use html::Html;

/// A component is a function that writes into a page.
fn guest(list: &mut Html, name: &str, site: &str) {
    list.element("li", &[], |item| {
        item.element_text("a", &[("href", site)], name);
    });
}

fn main() {
    let mut page = Html::new();
    page.doctype().element("html", &[("lang", "en")], |html| {
        html.element("head", &[], |head| {
            head.void("meta", &[("charset", "utf-8")]);
            head.element_text("title", &[], "Guests");
        });
        html.element("body", &[], |body| {
            body.element("ul", &[], |list| {
                guest(list, "Ana", "https://example.com");
                guest(list, "<script>alert(1)</script>", "javascript:alert(1)");
            });
        });
    });
    let _ = stdout().write_all(page.as_str().as_bytes());
}
```

It prints this, on one line:

```html
<!DOCTYPE html>
<html lang="en">
  <head><meta charset="utf-8"><title>Guests</title></head>
  <body><ul>
    <li><a href="https://example.com">Ana</a></li>
    <li><a href="about:invalid">&lt;script&gt;alert(1)&lt;/script&gt;</a></li>
  </ul></body>
</html>
```

The second guest tried to put a script on the page twice, and got text and a dead link. CI builds this program on every change, and the compiler proves that it cannot panic.

## What is in it

| Part | What for |
|---|---|
| `element`, `element_text`, `void` | An element with a body, with text, or with neither, such as `<br>`. Its end tag cannot be forgotten |
| `text`, `number` | Text and numbers |
| `append` | One piece of a page inside another |
| `doctype` | The first line of a page |
| `Html::trusted` | Markup that you vouch for, such as an icon of your own. Search for this name to see every place that does it |
| `as_str`, `into_string`, `len`, `is_empty` | The result |
| `escape_text`, `escape_attribute` | The escaping alone |

## What it keeps out

- **Text never becomes markup.** `<`, `>`, `&` and both quotes are escaped, in text and in attributes.
- **Names of elements and attributes are fixed in the source.** They cannot come from a request.
- **Links go only to safe places.** `javascript:`, `data:` and any scheme but `http`, `https` and `mailto` become `about:invalid`.
- **No script in attributes.** `onclick` and its like are left out, and so is `srcdoc`, which holds a whole page.

**It does not make `script` and `style` safe.** Browsers do not read what is inside those two as text. Put nothing from a request there.

## Use it in your app

In an app that [rattle-framework](https://github.com/jtrefry/rattle-framework/blob/main/docs/start.md) started, this is all:

```sh
python3 libs/rattle-framework/scripts/app.py add html
```

In any other, add this to `MODULE.bazel`, and `@rattle_html//:html` to the `deps` in `BUILD.bazel`:

```
bazel_dep(name = "rattle_html")
local_path_override(
    module_name = "rattle_html",
    path = "../rattle-html",
)
```

Rattle has no package registry, so an app names the folder of each library it uses.

## See the family in a live game

[![A hiker on a forest path at a coiled golden rattlesnake, with a red ring that shows how far it can bite.](https://raw.githubusercontent.com/jtrefry/rattle-trail/main/docs/images/trail.jpg)](https://rattletrail.com)

**[Play Rattle Trail now](https://rattletrail.com)**, free in your browser. It is a multiplayer 3D game, and the showcase for the whole family. Its pages are built with this `Html` type. The [game's code](https://github.com/jtrefry/rattle-trail) is open too.

## Read this before you ship

- **Rattle is a research preview.** Anthropic says it is not security audited and should not be used in production. The same goes for this library.
- **What is proved:** memory safety, and that no function here can panic, whatever it is given. The escaping is tested, not proved. Rattle's [threat model](https://github.com/anthropics/rattle/blob/main/rattle/docs/THREAT_MODEL.md) says what its proofs rest on.
- **Running out of memory** still ends the process.

## The family

This library is one of many small ones, each with one job, so that an app carries only what it uses. It is built on Rattle's standard library only. [rattle-framework](https://github.com/jtrefry/rattle-framework) has [the goals](https://github.com/jtrefry/rattle-framework/blob/main/docs/goals.md), and [how the libraries fit together](https://github.com/jtrefry/rattle-framework/blob/main/docs/dependencies.md).

To work on this library, start with [AGENTS.md](AGENTS.md), and test with `bazel test //...` on x86-64 Linux.

The snake at the top is Rainbowfall. It was drawn with the tools of [Rattle Trail](https://github.com/jtrefry/rattle-trail), and is not in the game yet.

MIT License. See [LICENSE](LICENSE). An independent project, not affiliated with Anthropic.
