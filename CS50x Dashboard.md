---
course: CS50x
type: dashboard
source: notion-export
created: 2026-05-15
---

# CS50x Dashboard

## Progress  
  
```dataviewjs  
const file = app.vault.getAbstractFileByPath(dv.current().file.path);  
const content = await app.vault.cachedRead(file);  
  
// Grab only the Lectures section  
const lecturesSection = content  
.split(/^## Lectures\s*$/m)[1]  
?.split(/^## /m)[0] ?? "";  
  
const rows = lecturesSection  
.split("\n")  
.map(line => line.trim())  
.filter(line =>  
line.startsWith("|") &&  
!line.includes("---") &&  
!line.includes("Week | Lecture")  
);  
  
const parsed = rows.map(row => {  
const cols = row  
.split("|")  
.map(col => col.trim())  
.filter(Boolean);  
  
return {  
week: cols[0] ?? "",  
lecture: cols[1] ?? "",  
link: cols[2] ?? "",  
status: cols[3] ?? "",  
tasks: cols[4] ?? "",  
notes: cols[5] ?? ""  
};  
});  
  
const total = parsed.length;  
  
const normalize = value => value.toLowerCase().trim();  
  
const finished = parsed.filter(r =>  
["finished", "done", "complete", "completed"].includes(normalize(r.status))  
).length;  
  
const reading = parsed.filter(r =>  
["reading", "in progress", "started", "watching"].includes(normalize(r.status))  
).length;  
  
const blank = parsed.filter(r =>  
normalize(r.status) === ""  
).length;  
  
const notStarted = parsed.filter(r =>  
["not started", "todo", "to do"].includes(normalize(r.status))  
).length + blank;  
  
const tasksComplete = parsed.filter(r =>  
["done", "complete", "completed", "finished"].includes(normalize(r.tasks))  
).length;  
  
const tasksNotDone = parsed.filter(r =>  
!["done", "complete", "completed", "finished"].includes(normalize(r.tasks))  
).length;  
  
const percent = total === 0 ? 0 : Math.round((finished / total) * 100);  
  
dv.paragraph(`**Overall progress:** ${percent}%`);  
  
dv.table(  
["Metric", "Count"],  
[  
["Lectures", total],  
["Finished", finished],  
["Reading / In Progress", reading],  
["Not started / blank", notStarted],  
["Tasks complete", tasksComplete],  
["Tasks not done", tasksNotDone]  
]  
);  
  
dv.paragraph(`<progress value="${finished}" max="${total}"></progress> ${finished}/${total} lectures finished`);  
```

## Lectures

| Week | Lecture                                                           | CS50 Link                                         | Status      | Tasks    | Notes                                           |
| ---: | ----------------------------------------------------------------- | ------------------------------------------------- | ----------- | -------- | ----------------------------------------------- |
|    0 | [Scratch](https://cs50.harvard.edu/x/2023/weeks/0/)               | [Open](https://cs50.harvard.edu/x/2023/weeks/0/)  | Not Stated  | Not done | [[CS50x/Notes/Week 00 - Scratch]]               |
|    1 | [C](https://cs50.harvard.edu/x/2023/weeks/1/)                     | [Open](https://cs50.harvard.edu/x/2023/weeks/1/)  | Not started | Not done | [[CS50x/Notes/Week 01 - C]]                     |
|    2 | [Arrays](https://cs50.harvard.edu/x/2023/weeks/2/)                | [Open](https://cs50.harvard.edu/x/2023/weeks/2/)  | Not started | Not done | [[CS50x/Notes/Week 02 - Arrays]]                |
|    3 | [Algorithms](https://cs50.harvard.edu/x/2023/weeks/3/)            | [Open](https://cs50.harvard.edu/x/2023/weeks/3/)  | Not started | Not done | [[CS50x/Notes/Week 03 - Algorithms]]            |
|    4 | [Memory](https://cs50.harvard.edu/x/2023/weeks/4/)                | [Open](https://cs50.harvard.edu/x/2023/weeks/4/)  | Not started | Not done | [[CS50x/Notes/Week 04 - Memory]]                |
|    5 | [Data Structures](https://cs50.harvard.edu/x/2023/weeks/5/)       | [Open](https://cs50.harvard.edu/x/2023/weeks/5/)  | Not started | Not done | [[CS50x/Notes/Week 05 - Data Structures]]       |
|    6 | [Python](https://cs50.harvard.edu/x/2023/weeks/6/)                | [Open](https://cs50.harvard.edu/x/2023/weeks/6/)  | Not started | Not done | [[CS50x/Notes/Week 06 - Python]]                |
|    7 | [SQL](https://cs50.harvard.edu/x/2023/weeks/7/)                   | [Open](https://cs50.harvard.edu/x/2023/weeks/7/)  | Not started | Not done | [[CS50x/Notes/Week 07 - SQL]]                   |
|    8 | [HTML, CSS, JavaScript](https://cs50.harvard.edu/x/2023/weeks/8/) | [Open](https://cs50.harvard.edu/x/2023/weeks/8/)  | Not started | Not done | [[CS50x/Notes/Week 08 - HTML, CSS, JavaScript]] |
|    9 | [Flask](https://cs50.harvard.edu/x/2023/weeks/9/)                 | [Open](https://cs50.harvard.edu/x/2023/weeks/9/)  | Not started | Not done | [[CS50x/Notes/Week 09 - Flask]]                 |
|   10 | [Emoji](https://cs50.harvard.edu/x/2023/weeks/10/)                | [Open](https://cs50.harvard.edu/x/2023/weeks/10/) | Not started | Not done | [[CS50x/Notes/Week 10 - Emoji]]                 |

## Notes Index

- [[CS50x/Notes/Week 00 - Scratch|Week 00 - Scratch]]
- [[CS50x/Notes/Week 01 - C|Week 01 - C]]
- [[CS50x/Notes/Week 02 - Arrays|Week 02 - Arrays]]
- [[CS50x/Notes/Week 03 - Algorithms|Week 03 - Algorithms]]
- [[CS50x/Notes/Week 04 - Memory|Week 04 - Memory]]
- [[CS50x/Notes/Week 05 - Data Structures|Week 05 - Data Structures]]
- [[CS50x/Notes/Week 06 - Python|Week 06 - Python]]
- [[CS50x/Notes/Week 07 - SQL|Week 07 - SQL]]
- [[CS50x/Notes/Week 08 - HTML, CSS, JavaScript|Week 08 - HTML, CSS, JavaScript]]
- [[CS50x/Notes/Week 09 - Flask|Week 09 - Flask]]
- [[CS50x/Notes/Week 10 - Emoji|Week 10 - Emoji]]

## Suggested Workflow

1. Open the note link in the **Notes** column.
2. Let Obsidian create the note if it does not already exist.
3. Add lecture notes, key concepts, commands, questions, and tasks.
4. Update the dashboard status as you progress.

