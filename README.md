# CS 216: Image Understanding (UC Irvine, Winter 2027)

Course website, served at https://jhoffman.github.io/cs216-w27/.
Plain Jekyll 4 with no theme, adapted from the CS 117 Fall 2026 site
([`cs117-fa26`](https://github.com/jhoffman/cs117-fa26)). Styles share token names with the homepage (`jhoffman.github.io`).

## Updating content

| What | Where |
|---|---|
| Course name, class time and room, Canvas and Ed links, contact email | `_config.yml` (an empty Canvas or Ed link shows "coming soon" on the home page) |
| Class sessions, papers, and skill lessons | `_data/schedule.tsv` |
| Every deadline | `_data/assignments.yml` |
| Instructor card and office hours | `_data/staff.yml`, with the photo in `assets/images/` |
| How sessions run, how to prepare one, lessons, and reviews | `seminars.md` |
| Project instructions, idea bank, and starting repositories | `project.html` |
| Policies and grading | `syllabus.md` (the grading weights must total 100%) |
| Textbooks and links | `resources.md` |
| Common questions | `faqs.md` |
| Home page text | `index.html` |
| Menu | the `nav` list in `_layouts/default.html` |

**The Schedule is the only page with dates.** Other pages link to it instead of repeating them. Anything still undecided is written as `[TBD: ...]`; run `grep -rn "\[TBD" --include=*.md --include=*.html .` to find what's left.

### Add or change a session

Add a tab-separated row to `_data/schedule.tsv`, in date order. It is safe to edit in Excel: dates can be `2027-01-04` or Excel's `1/4/27`.

| Column | Use |
|---|---|
| `week` | Week number, for your own reference |
| `date` | Date of the session. Leave empty on `subheading` rows |
| `topic` | Topic, starting with the section name. On a `subheading` row, the week title |
| `lesson` | Skill lesson, shown as a second line under the topic |
| `paper` | Paper title, or a textbook reading such as `FCV 1–3` |
| `link` | Paper URL. The title becomes a link, and screen readers also hear "(PDF)" when the URL contains `.pdf` |
| `citation` | Authors, venue, and year |
| `type` | The row's tag: `opener`, `lesson` (lesson + paper), `project`, `office` (optional office hours), `cancelled` (no class), or `final`. `subheading` starts a new week. Leave empty for no tag |
| `notes` | One-off note, shown in gray |

### Add or change a deadline

Add an entry to `_data/assignments.yml`:

```yaml
- title: "Review: DETR"
  type: review
  due: 2027-02-03
  time: "12pm"   # only if it isn't 11:59pm
  link: ""       # Canvas or handout URL; the title links to it once set
```

It appears as a "Due" label under the last row on or before its date, so a deadline on a day without class shows its own date in the label. If you move a session, move its review too.

Late work is not accepted. The policy is in the Syllabus, and the Schedule intro repeats it. In Canvas, set each assignment to close at its due time.

## Local preview

```bash
bundle install
bundle exec jekyll serve
```

Then open http://localhost:4000/cs216-w27/.

## Deploying

Every push to `main` builds and deploys the site through `.github/workflows/pages.yml`. In the repo, go to Settings > Pages and set Source to **GitHub Actions** (this only needs doing once).

`CONTEXT.md` and `PROMPT.md` are listed under `exclude` in `_config.yml`, so they are never published on the site. They are still readable in the repository if it is public.

## Accessibility (WCAG 2.1 AA)

The layout, colors, and tables are built to meet AA. When editing:

- **Headings:** each page's `<h1>` comes from `title:` in the front matter. Start page content at `##` and don't skip levels.
- **Colors:** use `--color-link` for text links, not `--color-accent`. The accent blue is only 3.3:1 on white, so keep it for borders and fills.
- **Link text:** make it descriptive ("ViT reviews", not "here"), and add `<span class="visually-hidden"> (PDF)</span>` to links that point to PDFs. It is read aloud but not shown.
- **Status:** never show status with color alone. Use the `.tag` labels.
- **Photos:** the staff photo uses `alt=""` because the name sits right next to it. Any other image needs real alt text.
- **Linked files:** slides, handouts, and PDFs must be accessible too. Export tagged PDFs, and caption any videos.
- **Checking:** before the quarter, run an [axe](https://www.deque.com/axe/devtools/) or Lighthouse check on each page.
