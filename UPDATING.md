# Updating the books, for Claude

## Rules

1. Read the page's `books` first. It is the truth, because the person edits it by hand.
2. Add what's missing and fill in blanks. Don't replace something they set.
3. Don't bring back a book they removed.
4. Don't guess. An unknown date stays blank.
5. If a date differs from another source, show the old and new dates and wait for a yes.
6. Finish by saying what you added and listing anything unclear.

## From Readwise

- On the page: Add a book, then Check Readwise. It looks at the 100 most recently finished books and everything in progress. It doesn't add covers, and it skips finished books with no date.
- When asked in chat: read their Readwise books, including editions. Match on title and author, ignoring subtitles.
- A Kindle edition means e-book. An Audible edition means audio only if it was finished or partly played. Otherwise leave the format blank.
- A start date equal to the finish date is usually import filler. Leave the start blank.
- Look for slips, such as a December book dated a year late, or a series finished out of order. Ask about them.

## From StoryGraph, Goodreads or a spreadsheet

Ask for their export file and map its columns to the fields in `SETUP.md`. Don't trust the listed edition as the format they read.

## Covers

Use the cover link from Readwise, or let the person choose a picture. Save a copy about 440 pixels wide, upload it to the artifact, and put its id in `cover`. Take `tint` from a main color in the cover, darkened until white text reads clearly on it. Check that each cover is the right book.

Keep covers out of any public copy of this repo.

## Kindle history (not tested yet)

This is a plan. The author is still waiting for their own files, so expect to adapt it.

1. Look at what Amazon sent before promising anything. Check for reading sessions, the date each book was acquired, and library loans.
2. **Best estimate:** the last real reading session for a book. Ignore brief opens, and watch for rereads.
3. **Fallback, if there are no sessions:** a book was probably finished around when the next one was downloaded. This goes wrong when books are bought in batches or never read, so list those separately.
4. Label every estimate. Never replace a date the person entered by hand.
5. Show one list and change nothing until they approve it. Then update the page, and Readwise too if they ask.
6. Keep the raw files out of the page and out of the repo.
