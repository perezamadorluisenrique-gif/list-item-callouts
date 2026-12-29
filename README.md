# List Item Callouts

Start a bullet with **!** and it turns red. **?** for a question, **$** for money. The bullets that matter in your meeting notes stand out while you type.

[![Install free](https://raw.githubusercontent.com/perezamadorluisenrique-gif/list-item-callouts/main/docs/install-free.svg)](https://obsidian.md/plugins?id=list-item-callouts)

![A weekly meeting note: bullets that start with !, ? and $ get a red, orange and green background as they are typed; a plain bullet stays plain](https://raw.githubusercontent.com/perezamadorluisenrique-gif/list-item-callouts/main/docs/cover.gif)

**Start here:** type `- ! Call Ana` in any note. That is all. Forgotten a symbol? Run **Make the list item a callout…** and pick it from a list.

| Start with | It means | Colour |
|---|---|---|
| `!` | Important | red |
| `?` | Question | orange |
| `$` | Money | green |
| `&` | Highlight | yellow |
| `@` | Person or place | cyan |
| `~` | Aside | purple |
| `%` | Low priority | grey |

## Why this one

- **It is still plain text.** `- ! Call Ana` reads fine in any other app, and if you remove the plugin nothing is lost.
- **See them all in one place.** A sidebar lists every important item, question or money item in this note or the whole vault. Click one to go to it.
- **Your List Callouts notes already work**, with the same symbols and colours, and one button brings over the ones you changed. Long notes and wrapped lines keep their colour.
- **Private.** No network access. The overview only reads your notes.

Free and open source, on desktop and mobile.

By the same author: [35 more free plugins](https://perezamadorluisenrique-gif.github.io/catalog/) and [a small shop](https://plugins.bolsterfy.com/obsidian-plugins?ref=readme-top-list-item-callouts).

## Example

```markdown
- & Milk, and the good bread
- [ ] ! Pay the rent before Friday
1. ? Ask Ana about the tickets
- @ Meet Tom at the station
```

It works in Live Preview, in Source mode and in Reading view, on desktop and
on mobile, in bullet, numbered and task lists.

## Coming from List Callouts

This plugin reads the same syntax as
[List Callouts](https://github.com/mgmeyers/obsidian-list-callouts), which has
not had a release since 2024, with the same characters and colours by
default, so notes written for it look the same. **Settings → Import from List
Callouts** copies the characters, colours and icons you set up there.

What is different:

- **Long notes keep their colours.** List Callouts stops drawing callouts when
  Obsidian has not finished reading a long note
  ([#75](https://github.com/mgmeyers/obsidian-list-callouts/issues/75),
  [#80](https://github.com/mgmeyers/obsidian-list-callouts/issues/80)). This
  plugin reads the lines on screen itself, so it never gives up.
- **Wrapped lines are coloured** with the item they belong to
  ([#48](https://github.com/mgmeyers/obsidian-list-callouts/issues/48),
  [#18](https://github.com/mgmeyers/obsidian-list-callouts/issues/18)), and in
  Reading view a callout item's sub-list sits inside its colour.
- **Commands** to add, change and remove a callout
  ([#47](https://github.com/mgmeyers/obsidian-list-callouts/issues/47),
  [#57](https://github.com/mgmeyers/obsidian-list-callouts/issues/57),
  [#71](https://github.com/mgmeyers/obsidian-list-callouts/issues/71)), each
  with an icon for the mobile toolbar.
- **Names for callouts**, shown in the picker, so you remember what `~` was for.

## The callouts

| Character | Default meaning | Colour |
|---|---|---|
| `&` | Highlight | yellow |
| `?` | Question | orange |
| `!` | Important | red |
| `~` | Aside | purple |
| `@` | Person or place | cyan |
| `$` | Money | green |
| `%` | Low priority | grey |

The character needs a space after it, so `- $5 each` stays a plain item. In
**Settings** you can change any character (one to three characters, such as
`!!` or `★`), its name and colour, show a [Lucide](https://lucide.dev) icon in
its place, add your own callouts, and restore the defaults. Code blocks, maths
and properties are never coloured.

Items nested under a callout take its colour in the editor too, as they do in
Reading view; a nested callout keeps its own colour for its own block (turn this
off with **Colour nested items**). Each callout also has a **Text colour**
besides its **Background**: pick one for the item's text, or reset it to use the
theme's. Links, tags and inline code keep their own colours. Settings warn when
a text colour has low contrast on the background in the light or dark theme.

## Commands

| Command | What it does |
|---|---|
| Toggle callout on the list item | Adds the first callout to the item under the cursor, or takes its callout away. A line that is not a list item becomes one. |
| Cycle callout type on the list item | Moves to the next callout in the list, and after the last back to none. |
| Remove callout from the list item | Takes the callout away. |
| Make the list item a callout… | Picks a callout by name or character from a list. |

Each works on every line of the selection, in one step of the undo history.
None has a hotkey by default; assign them in **Settings → Hotkeys**.

## Callout overview

**Open the callout overview** shows every callout item in one place, in the
right sidebar. Choose **This note** or **Whole vault**. Items are grouped by
callout, with its colour, character or icon and a count, and each shows its
text on one line (and, for the whole vault, the note it is in). Click an item
to jump to its line. The buttons at the top of the list show or hide one
callout at a time.

The list follows the note you are in and updates as you type. Code blocks,
maths and properties are left out, as everywhere else. The overview only
reads your notes; it never changes them. Obsidian puts it back where you had
it when you restart.

## Styling

The background strength is a CSS variable, `--lic-bg-opacity` (0.12 in light
themes, 0.18 in dark ones), and the corners follow `--lic-radius`. Override
them in a CSS snippet; `--lic-child-opacity` does the same for nested items in
the editor. Every callout line carries `data-lic="&"` (the character), for
snippets that style one callout differently; nested lines carry
`data-lic-parent="&"` and the class `lic-child`.

## Privacy

Everything happens in the editor. No network access, no telemetry.

## More plugins by Siulved54

Free, like this one:

- **[Task Rollover](https://obsidian.md/plugins?id=task-rollover)**: Roll unfinished tasks from your last daily note into today's when it is created, with a real undo.
- **[Zoom Into Section](https://obsidian.md/plugins?id=zoom-into-section)**: Zoom into a heading or list item to see only it and its contents, with a breadcrumb bar to climb back out.
- **[Typography as You Type](https://obsidian.md/plugins?id=typography-as-you-type)**: Curly quotes, dashes and ellipses as you type, kept out of code and maths, with Backspace to take one back.

[All 36 free plugins, with demos](https://perezamadorluisenrique-gif.github.io/catalog/)

### The shop

[![Visit the shop](https://raw.githubusercontent.com/perezamadorluisenrique-gif/list-item-callouts/main/docs/shop.svg)](https://plugins.bolsterfy.com/obsidian-plugins?ref=readme-list-item-callouts)

List Item Callouts is free and complete: it has no paid version. The shop sells optional extras for some of my other plugins, one payment each, no subscription. [Book Studio Pro](https://plugins.bolsterfy.com/plugins/book-studio-pro?ref=readme-list-item-callouts) lays out a book ready to print, [Update Radar Pro](https://plugins.bolsterfy.com/plugins/update-radar-pro?ref=readme-list-item-callouts) takes your plugins back to a day that worked, and there are ready-made vaults for [a book](https://plugins.bolsterfy.com/plugins/kdp-book-vault?ref=readme-list-item-callouts) or [a thesis](https://plugins.bolsterfy.com/plugins/thesis-report-vault?ref=readme-list-item-callouts).

The settings tab ends with a short version of this list. It is fixed text: it loads nothing and sends nothing.

Follow new plugins and updates on X: [@luenpereza](https://x.com/luenpereza)

## Languages

**Interface languages:** English, 简体中文, 日本語, 한국어, Español, Deutsch, Français, Português (Brasil) and Русский, following Obsidian's language setting. A translation that reads wrong? [Open an issue](https://github.com/perezamadorluisenrique-gif/list-item-callouts/issues/new/choose) with the text and what it should say.

## Installing

In Obsidian, open **Settings → Community plugins → Browse** and search for
"List Item Callouts".

## License

MIT
