# Standard Patrol & Events Report

This Ecoscope workflow creates a report on patrols and events recorded in EarthRanger over a period you choose. It builds an interactive dashboard and a Word report, in English, Spanish or Portuguese, that a site can send to its authority each month or quarter.

The report brings together where the patrols went and how much effort they put in, who went, what they found along the way, and maps of where effort and events cluster. It works for any EarthRanger site: every difference between sites is a setting on the config page.

<p align="center">
  <img src="docs/images/how-it-works.svg" alt="How the report is made: set up the workflow in Ecoscope, it reads the patrols and events from EarthRanger, and produces a dashboard and a Word report" width="100%">
</p>

---

## How to run it

Open the workflow in Ecoscope and fill in the config page from top to bottom. Only the first three need filling in; everything else has a default that works on a first run.

1. **Workflow Details:** a name for this run, for example `Los Alerces · October 2026`.
2. **Data Source:** the site's EarthRanger connection.
3. **Time Range:** the reporting period, usually a month or a quarter, with the site's timezone.
4. **Patrol Filter** (optional): tick **Team**, **Team Leader** or **Single Patrol** to narrow the patrols. A single patrol hides the settings that don't apply to it.
5. **Patrol Type:** which patrol types to include; empty means all.
6. **Patrol Effort:** how the effort table is grouped (patrol type, team, leader, individual patrol or an area of a map layer) and which columns it shows. Tick **Individual Ranger Effort** to add a table with one row per ranger. If your rangers are picked from a dropdown in the patrol details rather than added as team members, type that field's name in **Rangers From Patrol Details**; person-days and the ranger table then count those rangers.
7. **Patrol Grouping:** how patrol tracks are coloured on the map.
8. **Events:** all events in the period, or only the events linked to the patrols.
9. **Event Type** and **Event State:** which events to include; empty means all.
10. **Event Grouping:** group events by event type or by event category, in the tables, charts and map.
11. **Event Details:** show every field, or choose the fields per event type.
12. **Density Maps:** the grid cell size, in metres, for both density maps. Leave it at 0 to size the cells from the patrols (a twentieth of a typical patrol, e.g. 250 m).
13. **Report Settings:** the title, subtitle and language, and which sections the report includes (all are on by default).
14. **Download Event Attachments:** event photos are included in the report, up to 50 by default. Tick **Leave Out Event Photos** to skip them. Under the advanced options, **Photo Caption Position** puts each photo's caption to its left (the default), to its right, above or below it, and **Photo Caption Details** picks what the caption shows: event ID, event type, date, time, coordinates and, if ticked, the event's notes.
15. **Incident Storyboards** (optional): tick **Show Incident Storyboards** to add them to the dashboard. They are off by default.
16. **Data Export** (optional): file formats for the map's patrol tracks and events; GeoParquet by default.
17. Press **Run**.

**Base Maps** sits under Advanced and is already set up, so you can leave it as it is.

### What it reads from EarthRanger

- **Patrols** in the period, with their type, team and GPS route. Where the site records patrols as **legs** (a new leg when the transport, leader or team changes), each leg keeps its own leader, team and form.
- **Events** recorded in the period, with their type, category, state, priority, details and photos.
- **Incidents** (EarthRanger's collections of related events) dated in the period, with all of their events, for the storyboards.
- **Map layers** (optional), when you group patrol effort by area.

The report can only show what was recorded: a patrol without a GPS route has no distance, and a site that doesn't use legs or event states simply shows less.

---

## The dashboard

<p align="center">
  <img src="docs/images/dashboard.svg" alt="The dashboard: headline numbers, the tracks and events map, the effort and legs tables, density maps, event charts and event tables" width="100%">
</p>

The five numbers at the top give the period at a glance, each with a line showing how it changed over the period (by month, week or day, depending on its length). Below them, the map shows where patrols went and where events were recorded, the tables show effort and legs, and the density maps and charts show where and when things happened. The Word report is in the dashboard's files, ready to download, next to the map's data: the patrol tracks and the events as GIS files (GeoParquet by default; choose GeoPackage or CSV under **Data Export**). They are listed in the **Files** tab.

| On the dashboard | What it shows |
|---|---|
| Patrols | How many patrols there were in the period |
| Distance | How far they travelled, measured on the GPS routes |
| Patrol hours | How long they lasted in total |
| Events | How many events were recorded |
| Encounters per km on patrols | Events recorded within patrols for every km patrolled: core ecoscope's encounters per distance |
| Patrol tracks and events | The routes coloured by the patrol grouping, with the events marked |
| Patrol effort | Patrols, distance, hours and more for each group, with a total; groups run from least to most distance |
| Individual ranger effort | The same columns for each ranger (leader or member of a leg), when switched on |
| Patrol legs | Each leg's patrol, type, leader, team, start, end, distance and time |
| Patrol time density | Where patrols spent their time, as a share of all patrol time, per grid cell |
| Event density | How many events were recorded in each grid cell. Both density maps use the same cell size, named in the legend |
| Events | A sunburst: event categories in the centre, their types around them. Click a category to open it, click the centre to go back |
| Events over time | Events per week, month or quarter, stacked by type; switch to shares (100%) or lines. Each bar is labelled with its period's start; part periods at either end are starred and lighter |
| Event summary | Counts by type or category |
| Event records | One row per event, with the chosen details |
| Incident storyboards | Each incident's events in time order, with the time between them, when switched on |

Each event type keeps one colour on the map, the sunburst, the chart over time and the storyboards, busiest type first: the first eight stay distinct for colour-blind readers, the next eight add more hues, and any types past sixteen are grey. Patrol tracks use their own, deeper colours: one per patrol type (or team or leader), busiest first, ten distinct colours and then grey.

---

## The Word report

<p align="center">
  <img src="docs/images/word-report.svg" alt="The Word report page by page: cover and personnel, patrol effort, maps, event summary, incident storyboards and event details, photos and conclusions" width="100%">
</p>

The report follows the order a technician would write it in, with numbered sections. A section you switch off in **Report Settings** disappears and the numbering closes up.

- **Cover.** The title, subtitle, period, who generated it and when.
- **Headline figures.** Patrols, distance, hours, patrol days, events and encounters per km on patrols (core ecoscope's value, as on the dashboard).
- **Individual ranger effort.** When switched on, the effort columns for each ranger.
- **Personnel.** Who went on patrol, leg by leg.
- **Patrol effort.** The effort table, grouped as you chose.
- **Maps.** The patrol tracks with events, the patrol time density map and the event density map.
- **Event summary.** Events by type or category, the events sunburst, events over time (with its legend; on the dashboard the legend is behind a **Legend** button), and events by category and priority.
- **Incident storyboards.** When switched on and there are incidents, each incident's events in time order, a few incidents per page.
- **Event details.** One table of every event with its details, or one table per event type. An event's notes are shown with its details.
- **Photos.** The event photos with their captions, placed and filled in as set under **Download Event Attachments**.
- **Conclusions.** An empty box for the technician to write in.

Headings, captions and labels are in the language you chose, and times are in the timezone you chose.

---

## Common questions

**The run stops with "Patrol 70 not found in the report period".**
The patrol falls outside the dates you chose, or the number isn't right. Widen the time range and check the number in EarthRanger.

**The run stops with "No patrol in the period was led by …".**
The leader's name doesn't match any patrol leader in the period. The message lists the leaders it found; type the name as it appears there.

**The run stops with "Map Layer '…' not found or has no areas".**
The map layer chosen for grouping effort by area doesn't exist on the site, or it's empty. Pick another layer, or group effort another way.

**The dashboard and report are empty.**
No patrols or events matched the period and filters. Widen the time range or clear the filters.

**Distance shows 0 km for some patrols.**
Those patrols have little or no GPS route, for example when the tracking device was off.

**Can the report look different?**
Yes. The layout is a Word file in the task package, [`standard_patrol_events.docx`](https://github.com/wildlife-dynamics/wd-partner_tasks/blob/main/src/ecoscope-workflows-ext-standard-patrol-events/ecoscope_workflows_ext_standard_patrol_events/data/standard_patrol_events.docx). Ask the Ecoscope team for changes.

---

<sub>For developers: compiling, testing and releasing the workflow are covered in [DEVELOPMENT.md](DEVELOPMENT.md).</sub>
