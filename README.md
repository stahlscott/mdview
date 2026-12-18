# mdview

Read a Markdown file in a browser tab and copy it, a section at a time, into Slack or anywhere else without cleaning it up first.

<img src="docs/screenshot.png" alt="mdview showing example.md: a short intro and three drafts, each in a card with its own Copy button, including a table and a SQL block" width="640">

Terminal Markdown viewers pad and hard-wrap their output, so text copied from them arrives in Slack with stray spaces and broken lines. mdview renders the file as a page instead, with each `##` section in its own card and a **Copy** button on every card. Copy puts two versions on the clipboard:

- **HTML** for rich-text targets such as Slack, email and docs. Slack has no tables, so tables become aligned code blocks. Slack also mangles nested lists, so they become indented bullet lines. Lower-level headings become bold lines.
- **The section's original Markdown** for plain-text targets such as a terminal, GitHub or an issue tracker.

A **Copy all** button copies the whole document. Bare URLs become links, and links open in a new tab, so the page stays where it is.

**Edit** turns a card into a box of raw Markdown. Save (or ⌘↩) renders your version for review, and Copy then copies it. **Revert** undoes the last save, and **Original** goes back to the file's text. Edits stay in the page and never touch the file: they're kept in the browser's local storage, so they survive a reload. If the file's text for a section changes, for example when an agent rewrites it, that section's edits are dropped so you never copy a stale version.

**Done** collapses a section to its struck-through title, so you can see what's taken care of, and **Undo** brings it back. Copy all skips done sections. Like edits, this is kept in the browser, and a section comes back if the file's text for it changes.

It suits agent output that bundles several drafts in one file ("draft to Alice", "draft to Bob", "for you to review"): give each draft its own `##` heading and each gets its own Copy button.

Notes about a draft, such as where it goes, whether it's been sent, or which session wrote it, go in a GitHub-style callout. mdview shows them in a muted box and leaves them out of every copy:

```markdown
## Reply to Priya

> [!NOTE]
> **Goes to:** the #platform thread. You post it.

Hi Priya, the retry change is ready for review.
```

`[!TIP]`, `[!IMPORTANT]`, `[!WARNING]` and `[!CAUTION]` work the same way. Warnings and cautions get a red edge. GitHub and Obsidian render these callouts too, so the file still reads well outside mdview. An ordinary `>` quote is part of the message and is copied.

## Requirements

- [uv](https://docs.astral.sh/uv/). The script declares its one dependency, `markdown-it-py`, inline, and uv installs it on first run.
- The page bundles [markdown-it](https://github.com/markdown-it/markdown-it) 14.3.3 (MIT, `vendor/`) to render edits without a network connection.
- [cmux](https://cmux.com) 2.0 or later is optional. Inside cmux the page opens in a cmux browser tab. Elsewhere, or under an older cmux, it opens in your default browser with macOS `open`.

## Install

```sh
git clone https://github.com/stahlscott/mdview.git ~/code/mdview
ln -s ~/code/mdview/mdview ~/.local/bin/mdview   # any directory on your PATH
```

## Usage

```sh
mdview notes.md          # open as a tab in the current cmux pane
mdview --split notes.md  # open in a pane beside the current one
some-command | mdview    # read Markdown from stdin
```

Each mode reuses one tab per terminal you run it from, so running mdview again updates the page instead of opening another tab. `--split` uses the pane to your right if there is one, and splits only when there isn't. `--split` doesn't take focus, which makes it the better choice when an agent or other tool runs mdview for you.

Pages are written to `$TMPDIR/mdview/`.

To have an agent write files for mdview, point it at `mdview --help`. Its "Writing a file for mdview" section covers the sections, notes and `--split`.

`example.md` covers each kind of formatting mdview converts. Run `mdview example.md` to see it.
