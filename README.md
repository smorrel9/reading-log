# Reading log

A private library and book journal that runs as a page in Claude. Your books sit on a wall of covers, grouped by the month you finished them. Open one and it has its own page for thoughts, quotes and pictures.

**This is an early version.** If setup trips you up or something looks wrong, [open an issue](https://github.com/smorrel9/reading-log/issues) and say what happened.

There are no star ratings, goals or streaks. It is a place to keep what you read and what you thought about it.

![The library, with sample books](screenshots/library.png)

Books show as a plain colored cover until you add a picture. The samples are left that way.

![One book's page, with a thought and a quote](screenshots/book.png)

## What it does

- **A page per book.** Write a thought, save a quote or paste in a picture. Each one is dated and saves as you type.
- **Shelves by year.** The current year is grouped by month. Earlier years have a year picker.
- **Honest dates.** A finish date can be a day, a month, a year or blank. It never guesses.
- **Undo, and nothing erased.** Anything you remove waits in Removed until you put it back.
- **Readwise, if you use it.** One button brings in new books from [Readwise](https://readwise.io) and fills in blanks. It never replaces what you wrote.

## What you need

- A Claude account that can create artifacts with saved data. I built and tested this in the Claude desktop app's Code tab.
- Optional: Readwise, connected to Claude. Without it, you add books by hand.

## Set it up

Download or clone this repo, open the folder in Claude, and say:

> Read SETUP.md and set up my reading log.

Claude creates your own private copy. Your books live in your Claude account, not in this repo.

To bring in books and covers later, say "read UPDATING.md and update my reading log."

## Tip: ask Amazon for your Kindle history

If you read on Kindle, Amazon may hold the best record of what you read and when, including years you didn't track anywhere else. You can ask for a copy:

1. Open Amazon's help page, [Request Your Personal Information](https://www.amazon.com/gp/help/customer/display.html?nodeId=TP1zlemejtTn6pwYKS), and follow it to the request form.
2. Choose the Kindle data and submit.
3. Confirm the request if Amazon emails you, then wait. It isn't instant.

When it arrives, Claude can help you estimate finish dates from it. [UPDATING.md](UPDATING.md#kindle-history-not-tested-yet) has the method. **This part isn't tested yet.** I'm still waiting for my own files.

Those files can hold a lot about you. Keep them on your computer and out of any repo you share.

## Privacy

- The setup makes the page private, and only its owner can read or change the data.
- Readwise is only read by the page, and only when you press the button.
- Cover images aren't included here, because publishers own them.

## Made by

[Suzie Morrel](https://github.com/smorrel9) and [Claude](https://claude.com/claude-code). Suzie had the idea, made the calls and tested it on a real library. Claude wrote the code and the guides.

## License

[MIT](LICENSE). Use it, change it, share it.
