<p align="center">
  <img src="images/banner.png" alt="Pawmark: live Markdown notes for VS Code" width="860">
</p>

<p align="center">
  <b>Write Markdown. See your notes.</b><br>
  Pawmark hides the Markdown symbols while you write, so your notes look finished right inside the VS Code editor. No preview pane, no switching tabs.
</p>

<p align="center">
  <a href="#install">Install</a> ·
  <a href="#features">Features</a> ·
  <a href="#snippets">Snippets</a> ·
  <a href="#settings">Settings</a> ·
  <a href="#faq">FAQ</a>
</p>


---

## Why Pawmark

Most Markdown tools split your screen in two: the code on one side, the preview on the other. Pawmark has one view. Headings get bigger, `**bold**` turns bold, links show just their text, and images, maths and diagrams appear in the line where you wrote them. Move your cursor onto something and its Markdown comes back so you can edit it. Move away and it tidies itself up again.

Your files stay plain `.md`, so they still work on GitHub, Obsidian, Typora and everywhere else.

- **One view.** Edit and read in the same place.
- **Still VS Code.** Your keybindings, Vim mode, multi-cursor, search and other extensions keep working, because Pawmark decorates the normal editor and doesn't replace it.
- **Fast.** In long files only the visible part is parsed, and results are cached, so updates usually take well under 100 ms.
- **Standard Markdown.** It follows GitHub Flavoured Markdown, so what you see matches what GitHub shows.

<a id="install"></a>
## Install

1. Open **Extensions** in VS Code (<kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>X</kbd>).
2. Search for **Pawmark** and click **Install**.
3. Open any `.md` file. That's it.

Press <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>M</kbd>, or click the toggle button at the top right of the editor, to switch between the live view and plain Markdown.

<a id="features"></a>
## Features

### Headings that look like headings
`#` to `######` become real, sized headings, and the hash marks disappear.


### Bold, italic, underline, strikethrough and highlight

| You type | You see |
| --- | --- |
| `**bold**` | **bold** |
| `*italic*` | *italic* |
| `__underline__` | <u>underline</u> |
| `~~strikethrough~~` | ~~strikethrough~~ |
| `==highlight==` | a soft pink highlight |

Pawmark treats `__double underscores__` as **underline**, not bold, so you get both.


### Images, right in your notes
Images and GIFs show inline under the line that embeds them, or as a preview when you hover over the link. Paths work the same way as in VS Code's built-in preview: relative to the note, or to the workspace when they start with `/`. HTML `<img>` tags work too.


### Maths with LaTeX
Write `$inline$` or `$$display$$` maths and see it rendered. While you edit an equation, a live preview follows along.


### Diagrams with Mermaid
Put a flowchart, sequence diagram or Gantt chart in a ` ```mermaid ` block and it is drawn in place. Add lines to the block to make the diagram taller.


### Code
Inline `code` gets a subtle pill. Fenced code blocks get a clean background and keep VS Code's syntax colours.


### Tables, lists and checklists
Tables are drawn as clean cards: rounded border, tinted header, soft row stripes, and column alignment from your `:---:` markers. Inline code, highlights and links inside cells are styled too. Colours adapt to light, dark and high-contrast themes. Bullets become tidy symbols, and task lists turn into ☐ and ☑ boxes.

<img src="images/tables.png" alt="Pawmark tables in five different themes" width="760">


### Links without the clutter
`[text](https://a-very-long-url...)` shows only **text**. Run **Pawmark: Move Link URLs to the End of the Note** (also offered as a quick fix on links) to turn inline links into reference links. This keeps long URLs from making lines wrap early.

### Quotes, rules and HTML
Blockquotes get a side bar, `---` becomes a clean divider, and HTML tags are tucked behind a small `</>` marker. YAML and TOML front matter is left alone.

### Reveal as you go
Whatever is next to your cursor shows its Markdown again, so editing never feels hidden. Press <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>M</kbd> to show all of it at once.


<a id="snippets"></a>
## Snippets

Type a prefix in any Markdown file and accept the suggestion.

| Prefix | Inserts |
| --- | --- |
| `pm-note`, `pm-important`, `pm-warning` | A callout block |
| `pm-image` | An image with alt text |
| `pm-image-size` | An image with a set width |
| `pm-tasks` | A checklist |
| `pm-table` | A table starter |
| `pm-code` | A fenced code block |
| `pm-math` | A display maths block |
| `pm-mermaid` | A Mermaid flowchart |
| `pm-frontmatter` | Front matter and a note starter |
| `pm-divider` | A divider line |
| `pm-underline` | `__underlined text__` |
| `pm-highlight` | `==highlighted text==` |

<a id="settings"></a>
## Settings

Everything can be turned on or off under **Settings → Extensions → Pawmark**:

| Setting | Default | What it does |
| --- | --- | --- |
| `pawmark.heading` | on | Sized headings |
| `pawmark.emphasis` | on | Bold, italic, underline, strikethrough |
| `pawmark.highlight` | on | `==highlight==` |
| `pawmark.inlineImage.enabled` | on | Inline image previews |
| `pawmark.inlineImage.autoPreview` | on | Open image previews automatically |
| `pawmark.hoverImage` | on | Preview images on hover |
| `pawmark.latex` | on | Render maths |
| `pawmark.mermaid` | on | Render diagrams |
| `pawmark.table` | on | Render tables |
| `pawmark.tableAccentColor` | pink | Table header colour (hex, or `neutral`) |
| `pawmark.list` | on | Decorate lists |
| `pawmark.listBullets` | `["•", "◦", "▪"]` | Bullet symbol for each nesting level (`[]` keeps your own) |
| `pawmark.quote` | on | Decorate blockquotes |
| `pawmark.codeBlock` / `pawmark.inlineCode` | on | Decorate code |
| `pawmark.link` | on | Hide link URLs |
| `pawmark.html` | on | Tuck away HTML tags |
| `pawmark.horizontalRule` | on | Divider lines |
| `pawmark.cursorDisables` | on | Show Markdown next to the cursor |

To change the highlight colour, add this to your `settings.json`:

```json
"workbench.colorCustomizations": {
  "pawmark.highlightBackground": "#ff5fa23d"
}
```

<a id="faq"></a>
## FAQ

**The Comments panel opens when I open a note with images.**
Image previews use VS Code's comment threads. Set `"comments.openView": "never"` to stop the panel from opening.

**How do I keep image previews closed until I want them?**
Set `"pawmark.inlineImage.autoPreview": false`. Each image can then be opened from the icon next to its line.

**Lines with links wrap too early.**
VS Code works out wrapping from the full text, including hidden URLs. Run **Move Link URLs to the End of the Note** to fix it.

**Colours look off with a bracket colouriser.**
Bracket pair colourisers can clash with the rendering. Turn yours off for Markdown files.

**Does it change my files?**
No. Pawmark only changes how notes look in the editor. The file on disk is ordinary Markdown.

## Credits

Pawmark is made by **tay_pup**. It is built on [Markless](https://github.com/tejasvi/markless) by Tejasvi S. Tomar, used under the MIT licence. Thank you for the great foundation.

Found a bug or have an idea? [Open an issue](https://github.com/tay-pup/pawmark/issues).
