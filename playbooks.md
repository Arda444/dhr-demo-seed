# DHR Demo Seed — Playbooks

## Performance tabs

Goal: every performance management tab has visible data.

1. Inventory: periods, templates, reviews, goals, competencies, learning, nine-box, succession, recognition, calibration, appeals, surveys, settings.
2. Seed missing pieces (typical targets for ~20 demos):
   - Competencies (+ link learning resources)
   - `LearningResource` → `LearningPath` + `LearningPathItem` → assign (`EmployeeLearningAssignment` or auto-assign)
   - `PerformanceGoal` (KPI `goalCategory:0`, OKR, departmental `goalType:2`)
   - `RecognitionType` + `EmployeeRecognition`
   - `NineBoxAssessment/create-or-update` (`potentialScore`, period)
   - `CriticalPosition` + `SuccessorCandidate` (`candidateEmployeeId` required)
   - `PerformanceCalibration` → adjustments (`employeePerformanceReviewId`, `newScore`, `reason`) → `POST {id}/finalize`
   - Appeals: login as employee → `POST EmployeePerformanceAppeal/submit/{reviewId}` → resolve with `newStatus` **2=Approved / 3=Rejected** (appeal enum, not review enum)
   - Settings: `PUT /api/PerformanceSetting/upsert` (weights KPI+Competency+Manager+Behavior **= 100**)
3. Skill gap fills from expectations + review scores (`GET /api/SkillGap/company-wide`).
4. Review requests = `EmployeePerformanceReviewApproval/accessible` (needs PendingApproval reviews).

## Competency matrix

UI: **Pozisyon × Yetkinlik** expected levels 1–5.

1. `GET /api/PositionCompetencyExpectation/matrix` or `matrix?ouId={unitId}`
2. For every `position × competency`, set `expectedLevel` 2–5
3. `POST /api/PositionCompetencyExpectation/bulk-upsert` with array:
   `{ organizationalUnitPositionId, competencyId, expectedLevel }`
4. Chunk ~100 rows; verify `cells.length === positions × competencies`

## Documents (management)

Arda/admin: **5 requests from each user** + **5 sends to each user**.

### Request

```json
POST /api/ManagementDocumentRequest
{
  "employeeId": "...",
  "employeeFieldId": "...",
  "description": "Yönetim talebi: ...",
  "managementDocumentRequestStatus": 1
}
```

Prefer File Upload fields (`employeeFieldTypeId === "8"`) via
`POST /api/EmployeeField/intersectionByEmployeeIds` with a sample of employee IDs.
If none, reuse field IDs from existing requests.

Ensure document approval flow points to admin position when UI `by-position` stays empty:

- Unit: `UnitDocumentFlowStep` `{ approvalUnitPositionId, ownerOrganizationalUnitId }`
- Position: `UnitPositionDocumentFlowStep` `{ approvalUnitPositionId, ownerUnitPositionId }`

Verify with `GET /api/ManagementDocumentRequest/employee/{id}/all` (not only `by-position`).

### Send

Multipart only:

- Fields: `name`, `employeeId`, `managementDescription`, `employeeOtherDocumentStatus=1`, **`files`** (PDF File)
- Endpoint: `POST /api/EmployeeOtherDocument/management`

## Shifts

1. Assign `EmployeeShiftRule` per employee (morning/evening/rotation).
2. Run materialize for target month range.
3. Confirm demo employees have Jul–Aug (or requested) assignments.

## Payroll extras

1. Add `PaymentValue` rows for Prim / İkramiye / Genel Kesinti across employees × periods.
2. Recalculate each payroll period.
3. Never use dispute API for “Bordrolarım ödeme talebi”.

## Employee → manager fan-out (Sude pattern)

1. Set Sude (or source) position flows so each target manager is approver for the module.
2. Create N requests per manager (leave, OT, advance, payment, item, docs).
3. Clear temporary flow overrides after create.
4. For payment: `EmployeePaymentRequest` + position payment flow — **not** payroll dispute.

## Manager decisions (1 approve / 1 reject / 3 pending)

Per manager inbox module:

| Module | Approve / Reject hints |
|--------|-------------------------|
| Leave | `EmployeeLeaveRequestApproval` PUT with status 2/3 |
| OT | `EmployeeOvertimeRequestApproval` PUT `approvalStatus` |
| Advance | `.../approve` / `.../reject` |
| Payment | `.../approved/{id}` / `.../rejected/{id}` |
| Item | actionable = status **0**; status 1 already processed |
| Doc request (employee) | `PUT /api/EmployeeDocumentRequest/{id}` status 2/3 |
| Other doc | `PUT /api/EmployeeOtherDocument/approve` |

Leave 3 pending intentionally.

## Performance reviews (bulk)

1. Period + template with Self + Manager weights.
2. Create reviews for demos → self scores as employee → manager submit as admin.
3. Optional: calibrate + finalize → appeal window opens.
