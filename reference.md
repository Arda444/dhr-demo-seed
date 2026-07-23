# DHR Demo Seed — API Reference

## Common IDs (dhrdemo — confirm live)

| Entity | Typical value |
|--------|----------------|
| Unit D1-Tech | `1ba4df27-cd7e-4043-9538-623c10f88fb3` |
| Period 2026 | `330e458b-1558-4a93-beaf-d1de2c6834cd` |
| Template (kapsamlı) | `747693df-0f6f-4c7b-90e5-e7850b9c8d5f` |
| Arda employee | `14b351c8-73e1-4e63-ae29-eb06927315a2` |
| Arda Tester position | `ab989828-312e-44ec-a10e-ebc92573d6de` |
| Sude employee | `8d782095-2ed6-403b-be9c-e0f80246894c` |
| Demo employees | numbers `2001`–`2020` |

Re-resolve via API if environment differs.

## ReviewStatus (`Qr`)

| Value | Name |
|------:|------|
| 0 | Draft |
| 1 | SelfAssessmentInProgress |
| 2 | SelfAssessmentCompleted |
| 3 | ManagerReviewInProgress |
| 4 | PeerReviewInProgress |
| 5 | PendingApproval |
| 6 | Approved |
| 7 | Calibrated |
| 8 | Closed |
| 9 | Appealed |
| 10 | AppealWindow |
| 11 | AppealRaised |
| 12 | Cancelled |

## AppealStatus (`Fl`) — resolve `newStatus`

| Value | Name |
|------:|------|
| 0 | Submitted |
| 1 | UnderReview |
| 2 | Approved |
| 3 | Rejected |

## ManagementDocumentRequestStatus (`ji`)

| Value | Name |
|------:|------|
| 1 | PendingByEmployee |
| 2 | PendingByManagement |
| 3 | Approved |
| 4 | Rejected |
| 5 | Canceled |

## EmployeeOtherDocumentStatus (mgmt send)

| Value | Meaning |
|------:|---------|
| 1 | SendingByManagement |
| 2 | SendingByEmployee |
| 3 | SendingByManagementApprovedByEmployee |

## Key endpoints

### Performance
- `GET/POST /api/Competency`, `GET .../all`
- `GET /api/PositionCompetencyExpectation/matrix`, `POST .../bulk-upsert`
- `GET /api/SkillGap/company-wide?periodId=`
- `POST /api/LearningResource`, `LearningPath`, `LearningPathItem`
- `POST /api/LearningResourceCompetency/link`
- `POST /api/EmployeeLearningAssignment` / `auto-assign/{employeeId}`
- `POST /api/PerformanceGoal`
- `POST /api/RecognitionType`, `POST /api/EmployeeRecognition`
- `GET /api/EmployeeRecognition/feed`
- `POST /api/NineBoxAssessment/create-or-update`
- `POST /api/CriticalPosition`
- `POST /api/SuccessorCandidate` — field **`candidateEmployeeId`**
- `POST /api/PerformanceCalibration`, `POST {id}/adjustments`, `POST {id}/finalize`
- `GET/POST /api/EmployeePerformanceAppeal/...` (`window-status`, `submit/{reviewId}`, `resolve/{id}`, `by-position`)
- `PUT /api/PerformanceSetting/upsert`, `GET .../by-ou/{unitId}`, `GET .../effective/{unitId}`
- Reviews: `EmployeePerformanceReview`, approvals: `EmployeePerformanceReviewApproval/accessible`

### Documents
- `POST /api/ManagementDocumentRequest`
- `GET /api/ManagementDocumentRequest/by-position`
- `GET /api/ManagementDocumentRequest/employee/{id}/all`
- `POST /api/EmployeeOtherDocument/management` (multipart `files`)
- `GET /api/EmployeeOtherDocument/by-position`
- Flows: `UnitDocumentFlowStep`, `UnitPositionDocumentFlowStep`

### Approvals (manager inbox)
- Leave: `EmployeeLeaveRequestApproval` — `by-position`, PUT `/{id}`
- OT: `EmployeeOvertimeRequestApproval`
- Advance: `AdvanceApproval` — `pending`, `/{id}/approve`, `/{id}/reject`
- Payment: `EmployeePaymentRequestApproval` — `approved/{id}`, `rejected/{id}`
- Item: `EmployeeItemRequestApproval` — `approved/{id}`, `rejected/{id}`
- Employee docs: `PUT /api/EmployeeDocumentRequest/{id}`
- Other docs: `PUT /api/EmployeeOtherDocument/approve`

## Field types

`EmployeeFieldTypeId` `"8"` = File Upload (document matrix fields).

## Script tips

- Write runners under `%TEMP%\dhr-*.js`; use Playwright `chromium`.
- Cache SPA: download once to `%TEMP%\dhr-index.js` for payload archaeology (`new Za("api/...")`).
- Minimal PDF for sends: write a tiny valid PDF to `%TEMP%\dhr-demo-doc.pdf` if desktop PDF missing.
- Batch with small concurrency (5–10); always handle 429.
