# NCCU Course Crawler - Flag & API Specification

Reference for `main.py`'s flags, the helper scripts, and the SQLite tables they
write. Checked against the code on 2026/12/06 (`main` at `53fa92af`). For setup
and the common command see [README.md](README.md); for a Chinese overview see
[docs/README.md](docs/README.md).

## Settings

Semesters come from [`config.yaml`](config.yaml), read by `config.py`. Each
section of that file names the code that reads it.

| Setting | Value now | Used for |
|---|---|---|
| `target` (`config.YEAR`, `SEM`, `YEAR_SEM`) | `115`, `1`, `1151` | the semester being worked on: `--fast`, `--teacher`, the reconcile step, `backfill_syllabus.py`, `fetch_remain.py`, the default `--db` name |
| `crawl.semesters` (`config.CRAWL_SEMESTERS`, `main.py`'s `allSemesters`) | `1011` … `1151`, 29 semesters | `--course` without `--fast`, and `--rate` |
| `remain.semester` (`config.REMAIN_SEMESTER`) | `1151` | the `yearsem` that `fetch_remain.py` writes into `RESULT` |

`config.py` refuses to load when `target` is not in `crawl.semesters`.

Three semester lists are not settings. `config.py` derives them by scanning
`data/`, so adding a file is enough:

| Function | Files | Read by |
|---|---|---|
| `course_list_semesters()` | `data/course_list/<sem>.ods` (registrar's course list) | the reconcile step of `--course` |
| `course_result_semesters()` | `data/course_result/<sem>CourseResult.csv` | `--result` (`constant.COURSERESULT_YEARSEM`) |
| `pe_ge_semesters()` | `data/course_result/<sem>_pe_ge.pdf` | `import_pe_ge_results.py` |

`.env` holds only `STUDENTID` and `STUDENTPWD` (read in `constant.py`), needed
by `--teacher`.

All HTTP GETs go through `fetcher.get`: 3 retries with backoff (0 s, 2 s, 4 s)
and a timeout. The loops sleep 0.1 to 0.2 s between requests.

## Flags

### `--course`

Fetches the course catalog and syllabi into `COURSE`.

| Aspect | Details |
|---|---|
| Semesters | `target` only with `--fast`; otherwise every semester in `crawl.semesters` |
| Category list | `https://qrysub.nccu.edu.tw/assets/api/unit.json`; on failure the local `data/unit.json` |
| Course list | `https://es.nccu.edu.tw/course/zh-TW/:sem={sem} :dp1={dp1} :dp2={dp2} :dp3={dp3}`, levels left out when empty |
| Course details | `http://es.nccu.edu.tw/course/zh-TW/{courseId} /` and `http://es.nccu.edu.tw/course/en/{courseId} /` |
| Syllabus | the course's `teaSchmUrl` (`fetchDescription.py`) |

Order of queries. For each semester, every leaf `(dp1, dp2, dp3)` first, then
after each `(dp1, dp2)` subtree that pair with no `dp3`, after each `dp1` that
level alone, and finally the semester with no category. A broader query only
adds courses that none of its own narrower queries stored, so a course listed
under two branches keeps both rows. A leaf query that returns 500 or more rows
is logged as an error, because the API caps results; none of that leaf's rows
are stored, and the roll-up query above it picks them up.

Reconcile. For `target`, when `data/course_list/<target>.ods` exists, courses
in that list but not in the database are fetched by id and stored with empty
`dp1`/`dp2`/`dp3`. On 115-1 this brought coverage to 2,925 courses (commit
`d8dcbf70`).

Syllabus sections. Seven English headings map to fixed columns:

| Heading | Column |
|---|---|
| Course Description | `syllabus` |
| Course Objectives & Learning Outcomes | `objective` |
| Course Schedule & Requirements | `schedule` |
| Teaching Approach | `teaching_approach` |
| Evaluation Criteria | `evaluation` |
| Textbook & References | `textbook` |
| Course Policies on the Use of Generative AI Tools | `ai_policy` |

Any other heading becomes a `detail_<slug>` column, created on the fly
(`DB.ensureCourseColumns`); the slug is lowercase ASCII letters, digits and
underscores. A course whose `teaSchmUrl` points to NCCU's placeholder page
`emptyforqry.htm` has no syllabus at NCCU; it is not fetched, and the run prints
how many there were (72 on 115-1, commit `36c41140`).

### `--teacher`

Fetches teacher ids into `TEACHER`. Needs `.env`.

> [!WARNING]
> `--teacher` empties the iNCCU course tracking list of the account in `.env`
> (`main.py`, Pre-deleting) and removes the courses it added at the end.
> Courses tracked before the run are not restored. Use an account whose
> tracking list you do not need, or note the list down first.

| Aspect | Details |
|---|---|
| Semester | always `target`; `--fast` does not change it |
| Source courses | `COURSE` rows of `target`, so run `--course` first |
| How | logs in at `https://es.nccu.edu.tw/person/` with the iNCCU account (`User.py`, `util.get_login_url`), deletes every course on the tracking list, adds every `target` course through `https://es.nccu.edu.tw/tracing/`, then reads each tracked course's `teaStatUrl` (see below), and finally deletes the tracked courses again |
| `teaStatUrl` | `.../teaschm/{target}/statisticAll.jsp-tnum={id}.htm`: the id is taken from the URL. `.../teaschm/{target}/set20.jsp...` (several teachers): that page is fetched and each row gives a teacher's id. Any other form is skipped |

### `--rate`

Fetches teaching evaluation comments into `RATE`. The slowest flag.

| Aspect | Details |
|---|---|
| Semesters | every semester in `crawl.semesters`; `--fast` does not change it |
| Teachers | `TEACHER` table and `old_data/1112_teachers.json`. `old_data/1111_teachers.json` is read too, but the second merge in `main.py` starts again from the `TEACHER` table (`{**newTeacherList, **oldTeacherList}`), so its contents are dropped. This is a bug |
| Pages | `http://newdoc.nccu.edu.tw/teaschm/{semester}/statistic.jsp-tnum={teacherId}.htm`, then each course's comment page under `http://newdoc.nccu.edu.tw/teaschm/{semester}/` |

Courses that already have rows in `RATE` are skipped. `contentEn` is written
empty: the call to `translateRate.py` (Google Translate) is commented out.

### `--result`

Imports enrollment results into `RESULT`.

| Aspect | Details |
|---|---|
| Semesters | those with `data/course_result/<sem>CourseResult.csv`; now `1102`, `1111`, `1112`, `1121` |
| Source | each CSV row gives the course id, limit, enrolled count and last enrollment; name, teacher and time come from `https://es.nccu.edu.tw/course/zh-TW/:sem={sem}%20{courseId}%20/` |

### `--db`

Output SQLite file. Default `config.DEFAULT_DB`, which is `<target>.db`
(now `1151.db`).

### Summary

| Flag | Semesters | `--fast` changes it | Login |
|---|---|---|---|
| `--course` | `target` with `--fast`, else `crawl.semesters` | yes | no |
| `--teacher` | `target` | no | yes |
| `--rate` | `crawl.semesters` | no | no |
| `--result` | CSV files in `data/course_result/` | no | no |

## Helper scripts

The first three take the database path as their only argument and default to
`config.DEFAULT_DB`.

| Script | What it does |
|---|---|
| `backfill_syllabus.py` | Refetches syllabus sections for `target` courses that have none, skipping placeholder pages |
| `fetch_remain.py` | Reads the enrollment numbers on each `target` course's `subRemainUrl` page into `RESULT`, filed under `remain.semester`; resumable |
| `import_pe_ge_results.py` | Imports the registrar's PE and general-education result PDFs (`data/course_result/<sem>_pe_ge.pdf`) into `RESULT` |
| `courseList.py` | `readCourseList(path)` for the reconcile step; run directly it prints the ids in an `.ods` file |
| `fetchResult.py` | Older JSON output of the same CSVs `--result` reads: writes `./result/<teacher>/<course name>/courseResult/<sem>.json`, no database, no arguments |

## Database schemas

From `DB.py`.

### COURSE

One row per course per category it was found under.

```sql
COURSE (
  id TEXT NOT NULL, y TEXT, s TEXT, subNum TEXT, name TEXT, nameEn TEXT,
  teacher TEXT, teacherEn TEXT, kind INTEGER, time TEXT, timeEn TEXT,
  lmtKind TEXT, lmtKindEn TEXT, core INTEGER, lang TEXT, langEn TEXT,
  smtQty TEXT, classroom TEXT, classroomId TEXT, unit TEXT, unitEn TEXT,
  dp1 TEXT NOT NULL, dp2 TEXT NOT NULL, dp3 TEXT NOT NULL, point REAL,
  subRemainUrl TEXT, subSetUrl TEXT, subUnitRuleUrl TEXT, teaExpUrl TEXT,
  teaSchmUrl TEXT, tranTpe TEXT, tranTpeEn TEXT, info TEXT, infoEn TEXT,
  note TEXT, noteEn TEXT,
  syllabus TEXT, objective TEXT, schedule TEXT, evaluation TEXT,
  textbook TEXT, teaching_approach TEXT, ai_policy TEXT,
  -- plus detail_* columns added at run time
  PRIMARY KEY (id, dp1, dp2, dp3)
)
```

`id` is the 13-character course id: semester (4) + `subNum` (9).

### TEACHER

```sql
TEACHER (id TEXT, name TEXT, PRIMARY KEY (id, name))
```

### RATE

```sql
RATE (courseId TEXT NOT NULL, rowId TEXT NOT NULL, teacherId TEXT,
      content TEXT, contentEn TEXT, PRIMARY KEY (courseId, rowId))
```

### RESULT

```sql
RESULT (courseId TEXT, yearsem TEXT, name TEXT, teacher TEXT, time TEXT,
        studentLimit INTEGER, studentCount INTEGER, lastEnroll INTEGER,
        PRIMARY KEY (courseId))
```

`courseId` is `yearsem` plus the 9-character `subNum` (13 characters), so the
same course number in two semesters does not collide on the primary key.
`lastEnroll` is `-1` when the CSV leaves it empty.
