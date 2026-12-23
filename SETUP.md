# Setup, for Claude

You are setting up a private reading log for the person you're working with. The page is `index.html`. It needs a Claude artifact with a database and picture storage. A local file alone opens but can't save.

Tell them in a sentence what you're about to make, then:

1. **Ask two things.** Which year should get the first shelf of its own (default: this year)? Do they use Readwise?
2. **Set the year.** In `index.html`, find the line marked `SETTING` and change `FIRST`.
3. **Create the artifact** from `index.html`, titled "Reading log". It starts private. Keep it that way.
4. **Declare what the page may use.** Read the live version first, then declare:

   ```json
   {
     "db": { "rules": [{ "path": "", "read": "owner", "write": "owner" }] },
     "assets": {},
     "user": {}
   }
   ```

   The rule matters. It keeps the books and journal readable only by the owner.

   If they use Readwise and it's connected, add this too. The page looks for a connector named exactly `Readwise`:

   ```json
   "mcp": { "servers": [{ "server": "Readwise", "tools": ["books_list_books"] }] }
   ```

   Without it, you may see a warning that the page mentions `mcp` but doesn't declare it. That's expected, and the Readwise button stays hidden.

5. **Check it.** Open the page. It should say "Saved" and offer Add a book.
6. **Offer sample books.** `sample-books.json` maps each database path to its document, so they can look around first. Skip it unless they want it. Remove the samples when they're done, after asking.
7. **Give them the link,** and offer to bring in their books using `UPDATING.md`.

## Data

Two collections. Write dates as `YYYY-MM-DD`, `YYYY-MM`, `YYYY` or an empty string.

**`books/<id>`** (ids are 4 or more letters, digits, `-` or `_`)

| Field | What it holds |
| --- | --- |
| `title`, `author`, `series` | Text |
| `formats` | List of `ebook`, `audio`, `print`. Can be empty |
| `pages`, `minutes` | Numbers, 0 when unknown |
| `started`, `finished` | Dates |
| `status` | `reading`, `finished` or `stopped` |
| `shelf` | A year, only for a finished book with no date. Usually empty |
| `times` | How many times read, at least 1 |
| `take` | The person's one-line summary. Theirs to write, not yours |
| `cover` | Id of an uploaded picture, or empty |
| `tint` | Hex color behind the title. Pick a dark one, since white text sits on it |
| `source` | Where the record came from |
| `storygraph` | Empty, unless imported from there |
| `removed` | `true` hides it in Removed. Use this instead of deleting |

**`entries/<id>`**: `book` (the book's id), `kind` (`thought` or `quote`), `text`, `pics`, `gone`, `at` (ISO time), `removed`.

## Before changing the code

The saving, undo and conflict code is the delicate part. After touching it, test clear, pause, undo, a reload during a failed save, and two tabs open at once.
