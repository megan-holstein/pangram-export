# pangram-export

Export a complete [Pangram](https://www.pangram.com) AI-detection report as one HTML file: the full analyzed text, with every segment's classification in its tags.

Pangram's own PDF export stops at 50 pages, so a long manuscript's attribution gets cut off. This tool has no cap. It exists to hand the complete result to other tools and AI agents, so the output is plain and machine-readable rather than pretty.

An unofficial tool, not affiliated with Pangram Labs. It reads the same data Pangram's own report page loads, through an undocumented endpoint that Pangram may change at any time.

## Install

Requires Python 3.9 or later and nothing else.

```sh
curl -fsSL https://raw.githubusercontent.com/megan-holstein/pangram-export/main/pangram-export -o ~/bin/pangram-export
chmod +x ~/bin/pangram-export
```

Any folder on your `PATH` works in place of `~/bin`.

## Use

In Pangram, share the report with "anyone with the link" and copy the link. Then:

```sh
pangram-export '<Pangram share link>'          # writes ~/Downloads/<document title>.pangram.html
pangram-export '<link or report id>' -o out.html
pangram-export '<link>' --raw                   # also writes Pangram's raw JSON beside the HTML
```

Quote the link: its `&` would otherwise end the shell command.

## Output

- `<dl id="summary">`: Pangram's document-level numbers (headline, fractions, segment counts, model version).
- `<main id="text">`: one `<section>` per segment, in document order, carrying `data-label`, `data-ai-likelihood` (0 to 1), `data-confidence`, `data-edit-level` (when Pangram reports it), `data-start` and `data-end`.

```html
<section data-index="12" data-label="AI-Generated" data-ai-likelihood="0.9731" data-confidence="High" data-words="412" data-start="48210" data-end="50488">…</section>
```

Concatenating the sections' text reproduces the original exactly. Text outside every segment, if any, appears as `<section class="unscored">`.

Pangram's summary counts (such as `num_human_segments`) can differ from a count of the `data-label` values, because Pangram computes its summary separately. For attribution, trust the per-segment labels.

## How it works

Pangram's report page (`www.pangram.com/history/<id>`) loads its data from `https://web.pangram.com/api/history/<id>/`, which serves publicly shared reports without a login. The tool makes that one request; no browser is involved. A report that is not shared publicly answers 401, 403 or 404, and the tool says to change its sharing.

In the JSON, the full text is `prompt` and the segments are `response.overall.windows`. Their offsets count Unicode code points. A window's own `text` field is only a 100-character preview, so the tool slices each segment's text from `prompt`.

## Status

Published as-is. Issues and pull requests are welcome, but no support, roadmap or backwards compatibility is promised.

## License

MIT
