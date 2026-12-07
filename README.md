# Osysharp.MarkdownEditor — a rich markdown editor

A full editor over a `Markdown` property: rich and source modes, a document outline, find and replace, tables, maths
and diagrams. It saves only the sections that changed.

## Use case

Any app where people write long-form text that should stay plain markdown underneath — release notes, a knowledge
base, meeting minutes, product descriptions, support articles. Point the editor at a row's `Markdown` property and the
people writing get a real editor, while your data stays portable text that diffs, searches and renders anywhere.
Maths and diagrams load only when a document uses them, so a page of prose never pays for them.

![The editor over a release-notes document, with its outline beside it](docs/editor.png)

## Install

```osy
// app.osy
app Handbook {
  use Osysharp.MarkdownEditor@1;
  model "model/**/*.osy";
}
```

```console
osy lock      # resolves the package and pins its content address in osyrin.lock
```

## Using it

```osy
using Osysharp.MarkdownEditor;

entity Article {
  [Required] string Title;
  Markdown Body;
  security { allow read, update when IsAuthenticated; }
}

[Route("/articles/{id}")]
component ArticlePage(Guid id) {
  render {
    MarkdownEditor(ownerType: "Article", ownerId: id, property: "Body", outline: true);
  }
}
```

The editor reads and writes the property itself, through your app's own security rules: a save lands only for a caller
who may `update` the row that owns the property (and that member), and anyone else's is refused (HTTP 403) with nothing
written. The editor does not work that out for itself — a caller who may read the row but not update it still gets an
editable document, and the save reports `save failed (HTTP 403)`. Pass `readOnly: true` for a caller your page knows may
not update the row.

| prop | default | what it does |
|---|---|---|
| `ownerType` · `ownerId` · `property` | — | which row's `Markdown` property the document is |
| `readOnly` | `false` | show the document without editing |
| `placeholder` | `""` | text shown in an empty document |
| `label` | `""` | the document's name to a screen reader; empty is the property's name (`Notes`) |
| `face` | `editorial` | the reading typeface: `editorial`, `sans` or `serif` |
| `density` | `comfortable` | `comfortable` or `compact` |
| `outline` | `false` | the heading outline beside the document |
| `findQuery` · `replaceWith` | — | drive find and replace from your own toolbar |
| `extraItems` | `[]` | your own entries in the block menu, as `MenuEntry { Label, Run }` |

It raises `saved(updated, created, deleted)`, `dirty(isDirty)`, `findRequested(selection)` and
`matchesChanged(current, total)`, and takes the commands `FindNext`, `FindPrev`, `ReplaceOne`, `ReplaceAll`,
`ClearFind`, `DeleteBlock` and `TurnIntoHeading(level)`.

The editor saves by itself 1.2 s after the last keystroke, and once more when it is removed from the page (a closed
drawer, a followed link), so the last words typed are not lost. `dirty` is raised on every change of state, both ways.

## Build your own on top

**Add to it without forking.** The `Toolbar` slot is yours — put your own buttons in it, wired to the editor's
commands — and `extraItems` adds your own actions to the block menu:

```osy
MarkdownEditor(ownerType: "Article", ownerId: id, property: "Body",
  extraItems: [ new MenuEntry { Label = "Make it a heading", Run = () => MarkdownEditor.TurnIntoHeading(2) } ]) {
  slot Toolbar { c =>
    Row(gap: 1) {
      Button("Find next", onClick: c.FindNext);
    }
  }
}
```

**Fork it.** Fork this repository into your own GitHub account or organisation and rename the package to match —
`package Acme.Markdown` lives at `github.com/acme/markdown`, because a package's owner *is* its GitHub owner. The
control is a TypeScript shim over Milkdown and CodeMirror, built with the ordinary CLI:

```console
npm install
npm run chunks          # rebuild the maths and diagram chunks from node_modules
osy control build .     # regenerate the typed ABI, type-check the shim against it, bundle it, re-pin osyrin.lock
osy publish             # check the package and create the release
```

`markdown.control.check.ts` is generated from the declaration so `tsc` proves the shim uses only the public control
ABI — the same one your own controls get. Nothing in this package is privileged, which is what makes it a fair
starting point for a control of your own.

To work on your fork next to an app before publishing, list its directory in an `osy.workspace` file at your
repository root; a `use` of it then resolves to your local copy.

### What is in the source

| file | what it is |
|---|---|
| `MarkdownEditor.osy` | the `control MarkdownEditor` declaration — the kit's whole public surface, with `MenuEntry.osy` beside it |
| `markdown.ts` + siblings | the shim source (Milkdown, CodeMirror 6, the section-identity map) |
| `markdown.js` | the bundled shim, checked in — what a consumer's browser loads |
| `temml.js` / `temml.css` | the `Math` and `MathCss` chunks — 228 KB a document of prose never pays for |
| `diagrams/` | the `Diagrams` PACKAGE chunk: mermaid's 28 KB entry plus the engines one diagram actually reaches |
| `osyrin.lock` | the kit's OWN pins — bundle + chunks by content address. |
| `markdown.control.d.ts` / `.check.ts` | GENERATED by `osy control build` — the ABI, and the line that holds the shim to it |

## Examples

Taken from this package's own tests, which compile and run on every release, and from its reference page, whose examples are compiled when the site is built.

```osy
using Osysharp.Markdown;

// ⚠ This example DECLARES the control inline, because a documentation example compiles on its own with no manifest
// to carry a `use`. In your app you write `use Osysharp.MarkdownEditor@1;` instead and delete this block — the declaration
// arrives with the kit. What follows is `MarkdownEditor.osy`, trimmed to what this page uses.
control MarkdownEditor {
  contractVersion "1.1"
  participation headless
  props {
    string ownerType;
    Guid ownerId;
    string property;
    bool recordScoped = false;
    [Values(comfortable, compact)] string density = "comfortable";
    bool outline = false;
  }
  chunks { Math; MathCss; Diagrams; }
}

entity Article {
  [MaxLength(200)] string Title;
  Markdown Body;
}

[Route("/articles/{id}")] [AllowAnonymous]
component ArticlePage(Guid id) {
  var article = Article.Where(a => a.Id == id).First();
  render {
    Stack {
      Text(article.Title);
      MarkdownEditor(ownerType: "Article", ownerId: article.Id, property: "Body", outline: true);
    }
  }
}
```

From [the reference page](https://osysharp.com/reference/ui/markdown-editor-kit/).

## Learn more

- [The Osysharp.MarkdownEditor reference](https://osysharp.com/reference/ui/markdown-editor-kit/)
- [Osysharp.MarkdownEditor in the package catalogue](https://osysharp.com/packages/#osysharp-markdowneditor)
- [The Osy# reference](https://osysharp.com/reference/) — the language, the runtime and every kit
- [`llms-full.txt`](https://osysharp.com/llms-full.txt) — the whole reference and specification as one Markdown file, for a coding agent

## Licence

MIT — see [`LICENSE`](LICENSE). Third-party components keep their own terms: see [`THIRD-PARTY-NOTICES.md`](THIRD-PARTY-NOTICES.md).
