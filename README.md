# Strict share-grid grammar: an intentionally narrow example

This original standard-library Python exercise checks the shape of a synthetic five-tile share grid. It is not Wordle source, a live answer list, or a claim that every game uses this format. I maintain [Riddle List's Wordle guide](https://riddlelist.com/games/wordle/); that connection is why this small example exists. AI assisted preparation, and the executable cases were run locally.

## What passes

One to six rows, exactly five allowed tiles per row. Green, yellow, black and white squares are allowed. CRLF becomes LF, and optional Unicode presentation selectors are ignored. One final newline is accepted, but an empty line between rows is not. Spaces are deliberately rejected instead of silently stripped: a strict grammar should not quietly repair arbitrary input.

## What it cannot establish

A passing grid does not prove that the share is spoiler-free. A sender may include a revealing title, date, link, image, alt text or information outside the grid. Colors may themselves convey information, and an inaccessible color-only share needs an alternative description. This function does not inspect screenshots, prove an answer is correct, check a real publisher's terms, or protect private browser history.

## Run

Save `share_grid.py` and run `python share_grid.py`. No packages, network calls, accounts or real player data are used. The three test methods exercise 40 individual valid and invalid cases, including width boundaries, row limits, CRLF, presentation selectors, extra words and invisible characters. All example grids are synthetic.

## Adapting it

Start by writing down the real publisher's allowed share format, then change the grammar and fixtures together. Keep header validation separate from tile validation. If a format has variable-width rows or different symbols, this example should reject it until those rules have been specified. A permissive decoder is a different tool.

The last test replaces every cell in a five-tile row with each of five prohibited characters. The invalid examples also distinguish a final newline from an empty final row: the former is harmless under this explicit grammar, while the latter is rejected. These are deliberate boundary choices, not universal share-card rules.

This repository is a standalone educational example, not an export of Riddle List's private application or a change to its production behavior. No game code, artwork, daily solution or third-party dataset is reproduced.

## Complete source

Save the following as share_grid.py.

```python
"""A strict grammar for synthetic five-tile share rows, not a spoiler detector."""
import unittest

ALLOWED = {"🟩", "🟨", "⬛", "⬜"}


def check_grid(text):
    if not isinstance(text, str):
        return False
    text = text.replace("\r\n", "\n").replace("\ufe0f", "").replace("\ufe0e", "")
    if text.endswith("\n"):
        text = text[:-1]
    rows = text.split("\n")
    return 1 <= len(rows) <= 6 and all(
        len(row) == 5 and set(row) <= ALLOWED for row in rows
    )


class GridTests(unittest.TestCase):
    def test_valid(self):
        for text in ["🟩" * 5, "⬛" * 5 + "\n" + "🟨" * 5,
                     "⬜\ufe0f" * 5 + "\r\n"]:
            self.assertTrue(check_grid(text))

    def test_rejects_non_grid_text(self):
        for text in ["", None, 123, "APPLE", "🟩" * 4, "🟩" * 6,
                     "🟩" * 5 + " APPLE", " " + "🟩" * 5,
                     "🟩" * 5 + "\r", ("🟩" * 5 + "\n") * 7,
                     "🟩" * 5 + "\n\n", "🟩" * 4 + "\u200b"]:
            self.assertFalse(check_grid(text))

    def test_each_cell_position(self):
        for i in range(5):
            for replacement in ["A", "7", " ", "\u200b", "🔴"]:
                cells = list("🟩" * 5)
                cells[i] = replacement
                self.assertFalse(check_grid("".join(cells)))


if __name__ == "__main__":
    unittest.main()

```
