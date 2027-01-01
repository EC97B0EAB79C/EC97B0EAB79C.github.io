---
title: Gantt Chart from Notes
---
A script reads your task notes and draws a Mermaid Gantt chart. Obsidian shows Mermaid charts without a plugin.

## Set Up Dataview

1. Install and enable the community plugin **Dataview**.
2. In the settings of Dataview, enable **Enable JavaScript Queries**.

## Write a Task Note

Each task is one note with these properties and the tag `project`. The scripts do not read the folder `templates`.

| Property     | Value                                   |
|:------------ |:--------------------------------------- |
| `title`      | The name of the task                    |
| `section`    | The group of the task                   |
| `subsection` | The group in a chart of one section     |
| `startDate`  | The first day, as `YYYY-MM-DD`          |
| `endDate`    | The last day, as `YYYY-MM-DD`           |
| `status`     | `done`, `active`, or empty              |

Example note:
```yaml
---
title: Write the design
section: App
subsection: Design
startDate: 2027-01-04
endDate: 2027-01-15
status: active
tags:
  - project
---
```

- A task that is not `done` after its end date is red (`crit`).
- The section `Milestone` is always first. The other sections are in the order of their first start date.
- In a title, `:`, `%`, `#`, and `;` can break or change a Mermaid line. The scripts replace them with a space.
- The scripts skip a note without `section`, `startDate`, or `endDate`.

## Add a Chart

Each script is complete. Put it in a code block with the language `dataviewjs`, in a note of your vault.

Before you use a script, set `AXIS_START` and `AXIS_END` to the first and last day of your chart.

## One Chart with All Sections

```js
const AXIS_START = "2027-01-01"; // the first day on the time axis
const AXIS_END = "2027-12-31"; // the last day on the time axis
const today = dv.date("today");

const tasks = dv.pages('#project and -"templates"')
    .where(page => page.section && page.startDate && page.endDate)
    .array()
    .sort((a, b) => a.startDate - b.startDate);

// The tasks are in date order, so the groups are in date order too
function groupBy(items, getKey) {
    const groups = new Map();
    for (const item of items) {
        const key = getKey(item);
        if (!groups.has(key)) groups.set(key, []);
        groups.get(key).push(item);
    }
    return [...groups];
}

// toISOString() would change to UTC and can move a date by one day
const formatDate = date => date.toFormat("yyyy-MM-dd");

function taskLine(task) {
    const title = String(task.title ?? task.file.name).replace(/[:%#;]/g, " ");
    const late = task.endDate < today && task.status !== "done";
    const status = ["done", "active"].includes(task.status) && task.status;
    const tags = [late && "crit", status].filter(Boolean);
    const fields = [...tags, formatDate(task.startDate), formatDate(task.endDate)];
    return `${title} :${fields.join(", ")}`;
}

const sections = groupBy(tasks, task => task.section)
    .sort(([a], [b]) => (b === "Milestone") - (a === "Milestone"));

const lines = [
    "gantt",
    "title Project",
    "dateFormat YYYY-MM-DD",
    "inclusiveEndDates", // without it, a task of one day has no bar
    // Tasks of zero days set the ends of the axis
    `start : ${AXIS_START}, 0d`,
    `end : ${AXIS_END}, 0d`,
];
for (const [section, items] of sections) {
    lines.push(`section ${section}`, ...items.map(taskLine));
}

dv.paragraph(["```mermaid", ...lines, "```"].join("\n"));
```

## One Chart for Each Section

Each chart groups the tasks by `subsection`. A task without a `subsection` is in the group `Other`.

```js
const AXIS_START = "2027-01-01"; // the first day on the time axis
const AXIS_END = "2027-12-31"; // the last day on the time axis
const today = dv.date("today");

const tasks = dv.pages('#project and -"templates"')
    .where(page => page.section && page.startDate && page.endDate)
    .array()
    .sort((a, b) => a.startDate - b.startDate);

// The tasks are in date order, so the groups are in date order too
function groupBy(items, getKey) {
    const groups = new Map();
    for (const item of items) {
        const key = getKey(item);
        if (!groups.has(key)) groups.set(key, []);
        groups.get(key).push(item);
    }
    return [...groups];
}

// toISOString() would change to UTC and can move a date by one day
const formatDate = date => date.toFormat("yyyy-MM-dd");

function taskLine(task) {
    const title = String(task.title ?? task.file.name).replace(/[:%#;]/g, " ");
    const late = task.endDate < today && task.status !== "done";
    const status = ["done", "active"].includes(task.status) && task.status;
    const tags = [late && "crit", status].filter(Boolean);
    const fields = [...tags, formatDate(task.startDate), formatDate(task.endDate)];
    return `${title} :${fields.join(", ")}`;
}

function sectionChart(section, items) {
    const lines = [
        "gantt",
        `title ${section}`,
        "dateFormat YYYY-MM-DD",
        "inclusiveEndDates", // without it, a task of one day has no bar
        // Tasks of zero days set the ends of the axis
        `start : ${AXIS_START}, 0d`,
        `end : ${AXIS_END}, 0d`,
    ];
    for (const [subsection, subItems] of groupBy(items, task => task.subsection ?? "Other")) {
        lines.push(`section ${subsection}`, ...subItems.map(taskLine));
    }
    return ["```mermaid", ...lines, "```"].join("\n");
}

const charts = groupBy(tasks, task => task.section)
    .sort(([a], [b]) => (b === "Milestone") - (a === "Milestone"))
    .map(([section, items]) => sectionChart(section, items));

dv.paragraph(charts.join("\n\n"));
```
