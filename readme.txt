=== LW Code Beautifier Block ===
Contributors: lwitsolutions
Tags: code, syntax highlighting, code block, snippet, block
Requires at least: 6.5
Tested up to: 7.2
Requires PHP: 7.4
Stable tag: 1.2.2
License: GPL-2.0-or-later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

A code block with server-side syntax highlighting that stays inside your layout, also with long lines and unbroken strings.

== Description ==

LW Code Beautifier Block adds one block for code samples. It is built for three things: the block stays inside the content column of the theme, the code is highlighted and easy to read, and long text without spaces, such as URLs, hashes or base64 strings, wraps or scrolls inside the block instead of widening the page.

Features:

* **Stays in its column.** The block never becomes wider than the content area, not even in flex or grid layouts. Long lines either wrap inside the block or scroll inside the block, never the page.
* **Breaks unbroken strings.** In wrap mode a 300-character URL or token breaks at any character instead of pushing the layout sideways.
* **Highlights on the server.** No highlighting library is loaded in the browser and nothing flickers after loading. The page contains finished markup.
* **Readable fallback.** The post content keeps a plain `<pre><code>` copy of the code. If the plugin is ever deactivated, the code is still shown.
* **Copy and wrap buttons.** Readers can copy the code (line numbers are never copied) and switch line wrapping per block. The result of copying appears in a status line below the code, which screen readers announce; the button keeps its label and the keyboard focus.
* **Light and dark.** Colors follow the visitor's system setting, or a `data-theme="light|dark"` attribute or `dark` class on the page. All colors are CSS custom properties, so a theme can adjust them.
* **Line numbers, start number and highlighted lines.** Line numbers appear automatically from three lines on and can be switched on or off per block. A click on a line number selects that line for copying.
* **Long samples stay readable.** "Collapse long code" shows the first 15 lines of a long sample with a button for the rest; the whole code stays in the page, is printed and copied in full.
* **Comfortable editing.** The editor shows line numbers next to the code, marks highlighted lines while typing, switches a highlighted line with a click on its number and warns about very long lines.
* **Accessible.** The code is a named region, copy results are announced in a status line, buttons keep their focus, are large enough on touch screens and respect "reduce motion". Colors meet WCAG AA contrast in both schemes.

Supported languages: Apache, Bash/Shell, C-like languages (C, C++, Java, Go, Rust), CSS, Diff, Dockerfile, HTML/XML, HTTP, INI/TOML/.env, JavaScript, JSON, Markdown, nginx, PHP (also mixed with HTML), PowerShell, Python, SQL, TypeScript and YAML. "Detect automatically" picks one of them or falls back to plain text.

Existing Code blocks, Preformatted blocks and Code Block Pro blocks can be converted with the block's "Transform" menu.

The plugin stores no options, sets no cookies and makes no external requests.

= Adjusting colors =

Set any of the custom properties on `.cbb` in your theme, for example:

`.cbb { --cbb-bg: #101416; --cbb-border: #2d3748; --cbb-radius: 4px; }`

Available: `--cbb-bg`, `--cbb-fg`, `--cbb-head-bg`, `--cbb-border`, `--cbb-muted`, `--cbb-gutter`, `--cbb-mark`, `--cbb-keyword`, `--cbb-string`, `--cbb-number`, `--cbb-function`, `--cbb-variable`, `--cbb-type`, `--cbb-attr`, `--cbb-tag`, `--cbb-constant`, `--cbb-comment`, `--cbb-meta`, `--cbb-font`, `--cbb-font-size`, `--cbb-radius`, `--cbb-lang` (color mark of the language).

== Installation ==

1. Upload the plugin folder to `/wp-content/plugins/` or install it from the plugin directory.
2. Activate it.
3. In the block editor, add the block "Code Beautifier" and paste your code.

The plugin has no settings page. Everything is set per block in the block settings sidebar (panel "Code"):

* **Language:** "Detect automatically" (default) or one of the supported languages. The language can also be chosen in the block toolbar.
* **File name or caption:** optional text shown in the header of the block.
* **Line numbers:** "From three lines on" (default), "Always" or "Never".
* **First line number:** the number of the first line, for example for an excerpt from a longer file.
* **Highlight lines:** line numbers and ranges, for example `2, 5-7`. In the editor, a click on a line number switches that line too.
* **Wrap long lines:** on by default. When it is off, long lines scroll inside the block. Readers can switch it with the button above the code.
* **Collapse long code:** off by default. From 25 lines on, readers first see 15 lines and a button that shows all lines.

== Frequently Asked Questions ==

= Does it load JavaScript on every page? =

No. The script for the copy, wrap and "show all lines" buttons (under 10 KB, no dependencies) is loaded only on pages that contain the block. Whether the stylesheet is limited to those pages as well depends on WordPress and the theme: block themes load it only where the block is used, while classic themes may load the stylesheets of all blocks, this one included, on every page.

= What happens with shortcodes inside a code sample? =

They are shown, not executed. Square brackets are written as character references in the output.

= In which language are the button texts? =

In the language of the post. On a normal page view that is the language of the site. With Polylang, the language of the post is used also when the post is rendered in another language, for example in a REST response for a user with a different admin language; only the translation of this plugin is read for it, nothing else changes language. The preview in the editor uses the language of the user. Other multilingual plugins can set it with the filter `code_beautifier_block_locale` (arguments: locale, post ID).

= Can I turn off wrapping by default? =

Yes, per block in the block settings ("Wrap long lines"). Readers can still switch it with the button above the code.

== Screenshots ==

1. A PHP sample in the dark color scheme with a file name, line numbers and two highlighted lines.
2. Light mode: a long URL without spaces wraps inside the block instead of widening the page.

== Changelog ==

= 1.2.2 =
* Readme: the description now only describes what the block does, and the installation section explains every block setting. No code changes.

= 1.2.1 =
* New name for the plugin directory: LW Code Beautifier Block (text domain lw-code-beautifier-block). The block name `code-beautifier-block/code` is unchanged, so existing posts keep working.
* Line numbers have more contrast in the light and the dark scheme (4.9:1 and 5:1).
* The color mark of CSS is lighter in the dark scheme, and every language mark has a clearer outline.
* Wrap mode: wrapped rows continue under the indentation of their line, and the indentation stays with the first word of the line, so a line number never stands alone on an empty row. The front end adds a span around the indentation and a style variable on indented lines; the text and what is copied are unchanged.
* Editor: the chips say "Wraps on the page" or "Scrolls on the page" and explain why the field itself does not wrap.
* The saved block content is unchanged; existing blocks need no update.

= 1.2.0 =
* "Collapse long code" (block setting, off by default): from 25 lines on, readers first see 15 lines with a fade and a button that shows all lines. The whole code stays in the page, is printed in full and is copied in full.
* A click on a line number selects that line, ready to be copied; the status line says which line it is.
* After copying, a short flash over the code shows what was copied (not with "reduce motion").
* Editor: line numbers next to the code, highlighted lines are marked while editing, and a click on a number (Shift+click for a range, arrow keys and Space with the keyboard) switches the line in "Highlight lines".
* Editor: the head shows the length of the longest line when it is over 80 characters, with a note when the block does not wrap.
* The saved block content is unchanged; existing blocks need no update. The front-end markup only gains attributes on blocks with "Collapse long code".

= 1.1.0 =
* A colour mark for the language and a file symbol before the file name in the header of the block.
* The copy button shows a check mark after copying; the status line has a symbol for success or failure.
* Without wrapping, shadows at the edges show that a line goes on; the line under the pointer is lightly marked.
* Diff: added and removed lines are coloured across the whole width; highlighted lines also mark their number.
* Buttons are at least 40 pixels on touch screens; animations only without "reduce motion".
* Editor: language menu in the block toolbar, line count and wrap state in the head, and a check of the "Highlight lines" field.
* The saved block content is unchanged; existing blocks need no update.

= 1.0.2 =
* The copy button keeps its label; the result is shown and announced in a status line below the code. If copying fails, the code is selected and keyboard focus stays on the button.
* The code area is a named region for screen readers ("Code example: …").
* Button texts follow the language of the post, with Polylang also in REST responses. New filter `code_beautifier_block_locale`.

= 1.0.1 =
* The readme says exactly when the script and the stylesheet are loaded.
* Code comments explain the escaping of the code text. The block output is unchanged.

= 1.0.0 =
* First release.
