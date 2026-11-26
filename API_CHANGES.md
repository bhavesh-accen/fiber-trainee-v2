# Trainee dashboard · holiday and graduated states — API changes

**Approach.** Extend the existing trainee dashboard endpoint. There are **no new dashboard endpoints and no new tables**.
- The response gains three blocks: `dayContext`, `programState`, and `summary` (graduated only).
- Every existing field keeps its name and meaning, so the change is purely additive.

**Base path.** `/api/v2/users/trainees/{traineeId}`.
- 🟡 The first trainee Dashboard guide used `/api/v2/trainee/me/...`. Keep whichever path is already implemented; only the body changes.

**Conventions (unchanged).** v1 `ApiResponse` envelope · string IDs · `yyyy-MM-dd` in the **cohort time zone** · injected `Clock` · thresholds from `fiber_central_config`.

---

## 1. `GET {base}/dashboard`

### 1.1 `dayContext` (always present)

| Field | Type | Notes |
|---|---|---|
| `date` | date | Today in the cohort time zone |
| `type` | enum | `TRAINING_DAY` · `HOLIDAY` · `WEEKEND` · `BEFORE_START` · `AFTER_END` |
| `holiday` | object\|null | `{ name, calendarScope: NATIONAL\|REGIONAL\|SITE\|COHORT }`. Comes from the cohort's holiday calendar chain plus `fiber_cohort_holiday_exception`. |
| `break` | object\|null | Present on any non-training day. Fields:<br>• `lastTrainingDay { date, weekNo, dayNo, seqNo }`<br>• `resumesOn { date, weekNo, dayNo, seqNo, title, description, takeaways[] }`<br>• `daysUntilResume`<br>• `days[] { date, kind: HOLIDAY\|WEEKEND, name }` |
| `planPaused` | bool | `true` whenever `type` isn't `TRAINING_DAY` |
| `nothingDue` | bool | Always `true` on non-plan days |
| `remindersPaused` | bool | Reminder and no-activity jobs skip non-plan days |
| `nextBreaks[]` | array | Up to 3 upcoming holidays `{ date, name }`, after the current break |
| `graduationDate` | date | Taken from the cohort plan, so holidays are already accounted for |

### 1.2 `programState` (always present)

| Field | Type | Notes |
|---|---|---|
| `status` | enum | `fiber_enrollment.graduation_status`: `IN_TRAINING` · `READY` · `GRADUATED` · `EXTENDED` · `WITHDRAWN` |
| `readOnly` | bool | `true` for `GRADUATED` and `WITHDRAWN` |
| `graduation` | object\|null | `{ graduatedOn, certificateId, certificateUrl, classLabel }` when `GRADUATED` |

### 1.3 Which blocks are filled, per state

| Block | Training day | Holiday / weekend | Graduated |
|---|---|---|---|
| `kpis` | live | live (unchanged over the break) | final |
| `today` | ✅ | `null` → the UI shows the break hero | `null` |
| `thisWeek` | ✅ | ✅ (holiday dates carry `{ kind: "HOLIDAY", name }`) | `null` |
| `behind[]` | ✅ | ✅ (nothing new added) | `[]` |
| `nextCheckpoint` | ✅ | ✅ | `null` |
| `summary` | — | — | ✅ (§1.5) |

### 1.4 Sample · holiday (Thu, Nov 26 2026)
```json
{ "status": "SUCCESS", "message": "Dashboard fetched successfully", "data": {
  "programState": { "status": "IN_TRAINING", "readOnly": false, "graduation": null },
  "dayContext": {
    "date": "2026-11-26", "type": "HOLIDAY", "holiday": { "name": "Thanksgiving", "calendarScope": "NATIONAL" },
    "break": {
      "lastTrainingDay": { "date": "2026-11-25", "weekNo": 4, "dayNo": 3, "seqNo": 18 },
      "resumesOn": { "date": "2026-11-30", "weekNo": 4, "dayNo": 4, "seqNo": 19, "title": "Premises lab + test & turn-up",
                     "description": "Install at the premises in the lab, then test, turn up and explain AT&T Internet.",
                     "takeaways": ["Install at the premises", "Test and turn up service", "Have a confident customer conversation"] },
      "daysUntilResume": 4,
      "days": [ { "date": "2026-11-26", "kind": "HOLIDAY", "name": "Thanksgiving" }, { "date": "2026-11-27", "kind": "HOLIDAY", "name": "Day after Thanksgiving" },
                { "date": "2026-11-28", "kind": "WEEKEND", "name": null }, { "date": "2026-11-29", "kind": "WEEKEND", "name": null } ] },
    "planPaused": true, "nothingDue": true, "remindersPaused": true,
    "nextBreaks": [ { "date": "2026-12-24", "name": "Christmas Eve" }, { "date": "2026-12-25", "name": "Christmas Day" }, { "date": "2027-01-01", "name": "New Year's Day" } ],
    "graduationDate": "2027-01-08" },
  "kpis": { "programPct": 40, "lessonsDone": 54, "lessonsTotal": 98, "behind": 0, "checkpointsPassed": 1, "checkpointsTotal": 5, "ridesDone": 4, "ridesTotal": 15 },
  "today": null,
  "thisWeek": { "weekNo": 4, "days": [ { "date": "2026-11-25", "dayNo": 3, "kind": "TRAINING", "status": "DONE" }, { "date": "2026-11-26", "kind": "HOLIDAY", "name": "Thanksgiving" } ] },
  "behind": [], "nextCheckpoint": { "code": "RIDE_W6", "date": "2026-12-14" }
}, "timestamp": "2026-11-26T08:00:00-06:00" }
```
- **"When you're back" modules:** these come from the existing day endpoint for `resumesOn.seqNo`. A locked day returns module names and counts only.
  - 🟡 If that endpoint hides module names for locked days, add `modulesPreview[]` to the dashboard response instead.

### 1.5 Graduated · `summary` block
Each part below drives one section of the graduated dashboard. Every series is **bounded** (9 weeks, 45 days, 15 rides, 8 criteria, ≤ 10 milestones), and everything comes from existing tables.

| Field | Shape | UI section | Source (existing) |
|---|---|---|---|
| `totals` | `{ trainingHours, labHours, selfStudyHours, fieldHours, lessonsDone, lessonsTotal, onTimePct, lateCount }` | Hero stats, highlight tiles, "Where your time went" | `fiber_lesson` (`duration_min`, `lesson_type`) via `vw_lesson_status` (`DONE` vs `DONE_LATE`); `fiber_ride_along_participant.hours` |
| `cumulativeHoursByWeek[9]` | numbers | "Hours of training" sparkline | same, grouped by week |
| `attendance` | `{ present, late, absent, excused, ratePct, thresholdPct, onTimeArrivalPct, longestStreakDays, absencesAfterWeek }` | Attendance donut and stat boxes | `fiber_attendance` + `fiber_attendance_confirmation` (confirmed only) |
| `attendanceByWeek[9]` | `{ weekNo, present, late, absent, excused }` | Stacked bars | same |
| `dailyActivity[45]` | `{ seqNo, date, dayType, itemsCompleted }` | Learning-activity heatmap | `fiber_cohort_day` + `fiber_lesson_progress.completed_at` |
| `assessments[]` | `{ code, title, kind, display, value, scaleMax, passMark, passMarkLabel, result }` | Assessment bullet bars | `fiber_evaluation` (**released only**) + `fiber_evaluation_template.pass_rule` |
| `rides` | `{ logged, total, totalHours, avgHours, totalJobs, avgJobs, hoursPerRide[15], jobsPerRide[15] }` | Field tiles and sparklines | `fiber_ride_along_participant` |
| `rideReviews[]` | `{ code, weekNo, average, criteria: [{ key, label, score }] }` | Radar (W6 vs W9), trend line, "Biggest gains" | `fiber_evaluation_rating` for `RIDE_W*` (**submitted by the mentor only**) |
| `milestones[]` | `{ date, kind, title, detail }` | 9-week journey track | Plan start, released evaluations, first ride, graduation date |
| `badges[]` | `{ key, title, earnedOn, detail }` | "Skills you earned" | Derived from week completion + passed evaluations. 🟡 The mapping lives in config (`GRADUATE_BADGES`, JSON); no table. |
| `requirements[]` | `{ ruleType, label, met, detail }` | Certification requirements | `fiber_certification_requirement` |
| `teamNotes[]` | up to 3 × `{ authorName, authorRole, text, date, context }` | "What your team said" | Latest `fiber_coaching_message` from instructor, mentor and manager. 🟡 Only notes already shared with the trainee. |
| `coachingNotesCount` | int | Coaching notes link | `fiber_coaching_thread` |

```json
{ "data": {
  "programState": { "status": "GRADUATED", "readOnly": true,
    "graduation": { "graduatedOn": "2027-01-08", "certificateId": "FA-2611-0412", "certificateUrl": "/api/v2/users/trainees/101/certificate", "classLabel": "Class of Jan 2027" } },
  "dayContext": { "date": "2027-01-12", "type": "AFTER_END", "holiday": null, "break": null, "planPaused": false, "nothingDue": true, "remindersPaused": true, "nextBreaks": [], "graduationDate": "2027-01-08" },
  "kpis": { "programPct": 100, "lessonsDone": 98, "lessonsTotal": 98, "behind": 0, "checkpointsPassed": 5, "checkpointsTotal": 5, "ridesDone": 15, "ridesTotal": 15, "attendancePct": 98, "thresholdPct": 90 },
  "today": null, "thisWeek": null, "behind": [], "nextCheckpoint": null,
  "summary": {
    "totals": { "trainingHours": 282, "labHours": 125, "selfStudyHours": 45, "fieldHours": 112, "lessonsDone": 98, "lessonsTotal": 98, "onTimePct": 94, "lateCount": 6 },
    "attendance": { "present": 40, "late": 2, "absent": 1, "excused": 2, "ratePct": 98, "thresholdPct": 90, "onTimeArrivalPct": 95, "longestStreakDays": 24, "absencesAfterWeek": 4 },
    "attendanceByWeek": [ { "weekNo": 1, "present": 5, "late": 0, "absent": 0, "excused": 0 } ],
    "dailyActivity": [ { "seqNo": 6, "date": "2026-11-09", "dayType": "TRAINING", "itemsCompleted": 16 }, { "seqNo": 11, "date": "2026-11-16", "dayType": "RIDE", "itemsCompleted": 0 } ],
    "assessments": [ { "code": "SCC", "title": "Safety Competency Check", "kind": "EXAM", "display": "92%", "value": 92, "scaleMax": 100, "passMark": 80, "passMarkLabel": "Pass 80%", "result": "PASSED" } ],
    "rides": { "logged": 15, "total": 15, "totalHours": 111.5, "avgHours": 7.4, "totalJobs": 50, "avgJobs": 3.3, "hoursPerRide": [6.5, 7, 7.5], "jobsPerRide": [2, 2, 3] },
    "rideReviews": [ { "code": "RIDE_W6", "weekNo": 6, "average": 4.1, "criteria": [ { "key": "SAFETY_PPE", "label": "Safety & PPE on site", "score": 4 } ] } ],
    "milestones": [ { "date": "2026-11-19", "kind": "EVALUATION", "title": "Safety check", "detail": "92% · passed" } ],
    "badges": [ { "key": "SAFETY_CERTIFIED", "title": "Safety certified", "earnedOn": "2026-11-19", "detail": "Week 3 · 92%" } ],
    "requirements": [ { "ruleType": "ALL_LESSONS", "label": "All lessons & labs", "met": true, "detail": "98 / 98" } ],
    "teamNotes": [ { "authorName": "Tomás Nguyen", "authorRole": "Instructor", "text": "Dane was one of the most consistent people in the lab…", "date": "2027-01-07", "context": "Final note" } ],
    "coachingNotesCount": 11 }
} }
```
**Performance.** Once a trainee graduates, the summary never changes, so cache it per enrollment (`@Cacheable`, evicted only if an admin edits the record). There's no need for a snapshot table.

---

## 2. Downloads

| Method | Endpoint | Returns |
|---|---|---|
| GET | `{base}/certificate` | `application/pdf` · `Content-Disposition: attachment; filename="FiberAcademy_Certificate_FA-2611-0412.pdf"` |
| GET | existing learning-record export | CSV (no change) |

- **Certificate access:** allowed only when `GRADUATED`; otherwise `404 CERTIFICATE_NOT_FOUND`.
- **Certificate generation:** reuse the existing certificate PDF generator and the `fiber_certificate` row.

---

## 3. Read-only enforcement (server side)
- **Blocked actions.** Every trainee write is blocked while `programState.readOnly = true` and returns **`403 PROGRAM_COMPLETED_READ_ONLY`**. This covers:
  - lesson start/complete
  - exam
  - L1 feedback
  - coaching reply/ask/acknowledge
  - ride-along request
  - profile edits
- **One guard.** A single `TraineeWriteGuard` reads `fiber_enrollment.graduation_status`.
- **Still allowed.** GETs and downloads keep working.

## 4. Holiday rules (no schema change)
1. **No plan row on holidays.** A holiday is resolved from the calendar chain plus cohort exceptions, and a non-plan day has no `fiber_cohort_day` row.
2. **Daily jobs skip non-plan days.** `DayCloseJob`, `NoActivityJob` and `AttendanceReminderJob` don't run for them, so nothing is marked BEHIND and no reminders go out.
3. **Late-added holidays.** When a holiday is added after plan generation, the existing plan regeneration shifts the later days. `graduationDate` follows automatically.

## 5. Frontend switch
```text
if programState.readOnly            → graduated view (no write actions; downloads only)
else if dayContext.type == HOLIDAY  → holiday hero + break timeline + "When you're back"
else if dayContext.type == WEEKEND  → same layout, weekend copy
else                                → normal dashboard
```

## 6. Error codes
| HTTP | Code |
|---|---|
| 403 | `PROGRAM_COMPLETED_READ_ONLY` |
| 404 | `CERTIFICATE_NOT_FOUND` |
