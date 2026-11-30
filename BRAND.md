# Pawmark brand guide

## Name

**Pawmark**: a paw print + Markdown + a bookmark. It's short and easy to say. It nods to tay_pup without being a pun on the whole thing, and nothing on the VS Code Marketplace uses it.

- Extension ID: `tay-pup.pawmark`
- Commands, settings and colours: `pawmark.*`
- Snippet prefix: `pm-`
- Always written **Pawmark** (capital P, lowercase m). Never "PawMark" or "Paw Mark".

## Taglines

- Main: **Write Markdown. See your notes.**
- Short (Marketplace one-liner): *Live Markdown notes inside VS Code.*
- Playful (website, socials): *Leave your mark.* / *Notes that look finished while you write them.*

## Voice

Friendly, short and confident. Say what it does, not how clever it is. One small dog reference per page at most, so it stays charming rather than gimmicky.

## Colours

| Name | Hex | Use |
| --- | --- | --- |
| Ink | `#1E1B2E` | Backgrounds, Marketplace banner |
| Plum | `#2D2B55` | Cards, secondary background |
| Pawmark Pink | `#FF5FA2` | Main accent, icon, highlights, buttons |
| Lilac | `#B69CFF` | Secondary accent, links, diagrams |
| Paper | `#FFF7FB` | Light backgrounds, text on dark |

Pink on Ink is the signature pairing, and it sits naturally next to Shades of Purple and other dark themes.

## Type

- Headlines: **Fraunces** (soft, characterful serif), semibold.
- Body and UI: **Inter**.
- Code: **JetBrains Mono**.
All are free on Google Fonts.

## Logo / icon (generate in ChatGPT)

Save as `assets/icon.png`, 512×512 PNG.

> Design a VS Code extension icon for "Pawmark", a live Markdown notes extension. Flat vector, 512×512, transparent background. It must sit naturally beside the official C#, Python and Live Preview icons in the VS Code Extensions list: one bold, simple shape, no fine detail, readable at 28×28 pixels.
>
> Concept: a rounded-corner square tile in hot pink (#FF5FA2) with its top-right corner folded down like a dog-eared page, the fold in a slightly darker pink (#E0458A). Centred on the tile, a chunky paw print in off-white (#FFF7FB). Its main pad is shaped like a downward-pointing arrow (a nod to the Markdown "M↓" mark), with four round toe beans above it.
>
> Rules: no text or letters, no gradients beyond a very subtle one on the tile, no outlines or drop shadows, even padding of about 8% around the tile, crisp clean edges.

**Check it at small size:** shrink the image to 28×28. If you can't tell it's a paw on a page, ask for *"simpler, fewer shapes, thicker"*.

## Marketplace banner (generate in ChatGPT)

Save as `images/banner.png`, 1720×480.

> Wide 1720×480 banner for "Pawmark", a VS Code Markdown notes extension. Deep ink background (#1E1B2E) with a faint plum (#2D2B55) grid of tiny paw prints. On the left, the Pawmark icon (pink dog-eared tile with a white paw), then the word "Pawmark" in a soft semibold serif in off-white (#FFF7FB), with the line "Write Markdown. See your notes." underneath in a clean sans-serif in lilac (#B69CFF). On the right, a tilted dark code-editor window showing a beautifully formatted note: a large heading, a pink highlighted phrase, an underlined word, a checklist and a small flowchart. Flat, modern, crisp, no clutter.

## Screenshots to capture

Use a dark theme (Shades of Purple suits the brand), a 15–16 px editor font, the minimap and breadcrumbs off, and your window about 1400 px wide. Crop to just the editor. Save as PNG; record GIFs with ScreenToGif (Windows), keep them under 8 seconds and under 5 MB.

| File | What to show |
| --- | --- |
| `images/hero.gif` | Typing a short note from blank: `# C# Notes`, a sentence with **bold** and `__underline__`, then a three-item checklist. The formatting appears as you type. |
| `images/headings.png` | Headings `#` to `###`, each with a short line of text under it. |
| `images/emphasis.png` | One line each: bold, italic, `__underline__`, strikethrough, `==highlight==`. |
| `images/images.gif` | An image link that becomes an inline picture, then hovering over a second link for its preview. |
| `images/latex.png` | The quadratic formula inline, plus a display integral. |
| `images/mermaid.png` | A five-box flowchart (e.g. *Idea → Draft → Review → Publish*). |
| `images/code.png` | A short C# `class Program` block (your C# notes are perfect) with inline code above it. |
| `images/lists-tables.png` | A small variable-types table, a bulleted list and a checklist. |
| `images/reveal.gif` | The cursor moving along a line with a link and bold text, with the Markdown appearing and disappearing. |

Put the files in an `images/` folder in the GitHub repo. The README links to them, and the Marketplace loads them from GitHub automatically.

## Website copy (one-page site / GitHub Pages)

**Hero**
Write Markdown. See your notes.
Pawmark turns VS Code into a beautiful notes editor. It hides the Markdown as you type, while your files stay plain text.
[Install for VS Code]  [View on GitHub]

**Three cards**
- **One view, not two.** No split-screen preview. Your notes look finished where you write them.
- **Everything inline.** Images, LaTeX maths, Mermaid diagrams, tables and checklists, right in the editor.
- **Still your editor.** Vim mode, shortcuts, search and extensions all keep working.

**Strip**
Bold. Italic. <u>Underline</u>. Highlight. Strikethrough. Callouts. Code. Maths. Diagrams.

**Closing**
Free and open source. Made by tay_pup, built on Markless (MIT).
[Install Pawmark]

## Publishing checklist

1. Create the GitHub repo **tay-pup/pawmark** (public) and push this folder, including `images/`.
2. Generate `assets/icon.png` and `images/banner.png`, then take the screenshots above.
3. Create the publisher **tay-pup** at marketplace.visualstudio.com/manage (sign in with a Microsoft account).
4. In Azure DevOps, create a Personal Access Token with **Marketplace → Manage** scope.
5. Run `npm i -g @vscode/vsce`, then `vsce login tay-pup`, then `vsce publish` from this folder.
6. Once it's live, remove `"preview": true` from `package.json` for the next version when you're happy it's stable.
