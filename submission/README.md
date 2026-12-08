# Day 21 DMS — TV2 working README

Status: TV2's c2 and independent c1-r2 work has been exported and checked. Group QC and the final group decision are pending TV1's c1/c3 exports.

## Environment

- Local CVAT: Community 2.83.0 (`http://localhost:8080`)
- `dms_lab`: 1.1.0
- Guideline: `dms-lab-v1.1`
- Assignment code: TV2

## CVAT tasks

| Task | ID | Work |
|---|---:|---|
| `day21-g03-state-g03-c2` | 80 | TV2 c2 video annotation |
| `day21-g03-landmark-g03-c2` | 81 | TV2 c2 landmark task; group/UID and LaPa visibility reasons corrected |
| `day21-g03-state-g03-c1-r2` | 82 | Independent c1 video annotation |
| `day21-g03-landmark-g03-c1-r2` | 83 | Independent c1-r2 landmarks |

## Export and QC outputs

- c2: `exports/tv2_c2_done` → `work/tv2_c2_done` → `reports/tv2_c2_done` (**0 flags**)
- c1-r2: `exports/tv2_r2_final` → `work/tv2_r2_final` → `reports/tv2_r2_final` (**0 blocker, 0 error, 1 review**)
- Review and form records: `qc/review_log.csv`, `qc/qc_form.csv`
- TV2 summary: `submission/report.md`

The c1-r2 review is a clip-boundary event: frames 466–479 are eyes-closed and marked `partial_event`; the extracted 14-frame event remains `pending`, not a confirmed positive. The review log leaves its beyond-clip duration unresolved.

## Reproduce exports/checks

```powershell
.\.venv\Scripts\python.exe -m dms_lab export --manifest data/manifests --replica 1 --out exports/tv2_c2_done
.\.venv\Scripts\python.exe -m dms_lab normalize --input exports/tv2_c2_done --out work/tv2_c2_done
.\.venv\Scripts\python.exe -m dms_lab check --input work/tv2_c2_done --out reports/tv2_c2_done

.\.venv\Scripts\python.exe -m dms_lab export --manifest data/manifests --replica 2 --out exports/tv2_r2_final
.\.venv\Scripts\python.exe -m dms_lab normalize --input exports/tv2_r2_final --out work/tv2_r2_final
.\.venv\Scripts\python.exe -m dms_lab check --input work/tv2_r2_final --out reports/tv2_r2_final
```

Exports are immutable; use a new output directory after any CVAT change.

## Limits / pending group work

Gold comparison and accuracy remain `not_evaluated`. The CLI summary field `by_annotator` remains n/a even though `data/manifests/assignments.csv` records TV2. TV1's c1/c3 before/after exports are needed for merged QC, independent c1 agreement, and the final group decision. This README is not the final group submission.
