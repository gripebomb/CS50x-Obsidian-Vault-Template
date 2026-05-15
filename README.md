# CS50x Obsidian Vault Template

An Obsidian vault template for tracking progress through **CS50x** lectures, organizing lecture notes, and keeping a central dashboard for course study.

This template includes:

- A CS50x dashboard note
- A lecture progress table
- Dynamic progress tracking with DataviewJS
- Pre-linked lecture note files
- A notes index for quick navigation
- Direct links to CS50x lecture pages

## Preview

The main dashboard is designed to be the starting point for the vault:

```text
CS50x Dashboard.md
```

It includes:

- Overall course progress
- Lecture completion counts
- Task completion counts
- A lecture table with status fields
- Links to each CS50x lecture
- Obsidian links to individual lecture notes
- A notes index
- A suggested workflow

## Requirements

This vault template works best with the following Obsidian community plugin:

### Required

- [Dataview](https://blacksmithgu.github.io/obsidian-dataview/)

The dashboard uses a `dataviewjs` block to calculate progress from the lecture table. Without Dataview enabled, the dashboard will still show the lecture table and note links, but the progress section will not automatically update.

## Folder Structure

Recommended structure:

```text
CS50x/
├── CS50x Dashboard.md
└── Notes/
    ├── Week 00 - Scratch.md
    ├── Week 01 - C.md
    ├── Week 02 - Arrays.md
    ├── Week 03 - Algorithms.md
    ├── Week 04 - Memory.md
    ├── Week 05 - Data Structures.md
    ├── Week 06 - Python.md
    ├── Week 07 - SQL.md
    ├── Week 08 - HTML, CSS, JavaScript.md
    ├── Week 09 - Flask.md
    └── Week 10 - Emoji.md
```

## Dashboard

The dashboard contains a lecture table with the following columns:

| Column | Purpose |
|---|---|
| `Week` | CS50x week number |
| `Lecture` | Lecture title and CS50x page link |
| `CS50 Link` | Quick open link to the lecture page |
| `Status` | Your current progress for that lecture |
| `Tasks` | Whether lecture-related work is complete |
| `Notes` | Obsidian link to the lecture note |

The `Notes` column uses Obsidian wikilinks, for example:

```md
[[CS50x/Notes/Week 00 - Scratch]]
```

Clicking a note link opens the existing note or creates it if it does not already exist.

## Dynamic Progress Tracking

The dashboard's progress section is powered by DataviewJS.

When you update the `Status` or `Tasks` values in the lecture table, the progress section updates automatically when Obsidian renders the note.

The dashboard tracks:

- Total lectures
- Finished lectures
- Reading / in-progress lectures
- Not started / blank lectures
- Completed tasks
- Incomplete tasks
- Overall completion percentage

## Supported Status Values

The progress script recognizes the following `Status` values as complete:

```text
Finished
Done
Complete
Completed
```

The following values count as in progress:

```text
Reading
In Progress
Started
Watching
```

The following values count as not started:

```text
Not started
Todo
To do
```

Blank status cells are also counted as not started.

> Note: Keep spelling consistent for best results. For example, use `Not started` instead of `Not Stated`.

## Supported Task Values

The progress script recognizes the following `Tasks` values as complete:

```text
Done
Complete
Completed
Finished
```

Any other value, including `Not done`, is counted as incomplete.

## Suggested Workflow

1. Open `CS50x Dashboard.md`.
2. Start with Week 00.
3. Click the note link in the `Notes` column.
4. Take lecture notes in the linked note.
5. Update the lecture row's `Status` value.
6. Update the lecture row's `Tasks` value when related work is complete.
7. Return to the dashboard to review your progress.

Example row after completing Week 00:

```md
| 0 | [Scratch](https://cs50.harvard.edu/x/2023/weeks/0/) | [Open](https://cs50.harvard.edu/x/2023/weeks/0/) | Finished | Done | [[CS50x/Notes/Week 00 - Scratch]] |
```

## Installing as an Obsidian Vault

### Option 1: Use as a new vault

1. Download or clone this repository.
2. Open Obsidian.
3. Select **Open folder as vault**.
4. Choose the repository folder.
5. Enable the Dataview plugin.
6. Open `CS50x Dashboard.md`.

### Option 2: Copy into an existing vault

1. Copy the `CS50x/` folder into your existing Obsidian vault.
2. Enable the Dataview plugin.
3. Open `CS50x Dashboard.md`.
4. Adjust paths if needed.

## Customizing the Template

You can adapt this template for your own workflow by editing the dashboard table.

Ideas:

- Add a `Problem Set` column
- Add a `Due Date` column
- Add a `Confidence` column
- Add links to your submitted work
- Add tags to lecture notes
- Add checklists inside each weekly note
- Add a final project planning note

If you rename the notes folder, update the wikilinks in both the lecture table and the notes index.

## Troubleshooting

### The progress section is not showing

Make sure the Dataview plugin is installed and enabled.

In Obsidian:

```text
Settings → Community plugins → Dataview → Enable
```

Also make sure JavaScript queries are enabled in Dataview settings.

### The progress numbers are wrong

Check the values in the `Status` and `Tasks` columns. The script depends on consistent wording.

Recommended values:

```text
Status: Not started, Reading, Finished
Tasks: Not done, Done
```

### Clicking a note link creates a new file in the wrong place

Check that the wikilinks use the correct path:

```md
[[CS50x/Notes/Week 00 - Scratch]]
```

If your dashboard is already inside the `CS50x/` folder, you may prefer shorter links:

```md
[[Notes/Week 00 - Scratch]]
```

Use whichever path style matches your vault structure.

## Credits

This template is intended for students working through [CS50x](https://cs50.harvard.edu/x/), Harvard University's Introduction to Computer Science course.

This repository is not affiliated with Harvard University or the CS50 team.

## License

Choose the license that best fits your intended use.

Recommended options:

- MIT License for a simple open-source template
- Creative Commons Attribution 4.0 for a documentation-style template
- Creative Commons Attribution-ShareAlike 4.0 if you want derivatives to remain shareable

