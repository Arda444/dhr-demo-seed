---
name: dhr-demo-seed
description: >-
  Seeds and fills DHR demo environments via Playwright + authenticated API
  (CSRF). Covers performance management tabs, competency matrix, document
  request/send from management, shifts, payroll extras, multi-module employee
  requests, and manager inbox approve/reject/pending mixes. Use when the user
  asks to doldur/seed DHR demo, performans yonetimi sekmeleri, yetkinlik
  matrisi, dokuman talep/gonder, vardiya, bordro prim, Sude yonetici talepleri,
  or dhrdemo.d1-tech.com.tr data setup.
---

# DHR Demo Seed

Fill empty DHR demo screens with realistic data using **Playwright login + same-origin `fetch` + CSRF**.

## Inputs

| Input | Source |
|-------|--------|
| Base URL | User or `DHR_URL` (default often `https://dhrdemo.d1-tech.com.tr`) |
| Admin login | User / `DHR_EMAIL` + `DHR_PASSWORD` — **never commit passwords** |
| Scope | Module(s) named by user, or “hepsini doldur” |
| Demo employees | Typically numbers **2001–2020**, password often `Admin123!` |

Ask only for missing URL/credentials/scope. Prefer ephemeral `%TEMP%\dhr-*.js` scripts.

## Auth pattern (required)

1. Playwright → `/login` → fill email/password → wait until URL leaves `/login`.
2. In-page `fetch` with cookies + headers:
   - `X-XSRF-TOKEN` / `X-CSRF-TOKEN` from `XSRF-TOKEN` cookie
   - JSON: `Content-Type: application/json`
   - Multipart (doc send): **no** Content-Type header; field name `files`
3. Unwrap: `res.data?.data ?? res.data`. Treat `statusCode >= 400` / `error` as failure.
4. On **429**: exponential backoff (5s × attempt), retry.
5. Discover unknown payloads from cached SPA bundle (`%TEMP%/dhr-index.js`) or download main `/assets/*.js`.

## Workflow checklist

```
Progress:
- [ ] 1. Confirm URL + admin + scope; rename chat briefly
- [ ] 2. Login as admin; inventory current counts (GET list/all/by-position)
- [ ] 3. Seed master data (types, fields, flows → admin position if needed)
- [ ] 4. Seed requested modules (see playbooks below)
- [ ] 5. Multi-role steps (employee submit / manager approve) when required
- [ ] 6. Verify per-entity counts (min N each user/position)
- [ ] 7. Turkish summary table for the user
```

## Module playbooks

Read [playbooks.md](playbooks.md) for the module you are seeding. High-level map:

| User intent | Playbook |
|-------------|----------|
| Performans sekmeleri bos / doldur | Performance tabs |
| Yetkinlik matrisi puanla/kaydet | Competency matrix |
| Herkesten 5 dokuman talep + 5 gonder | Documents (management) |
| Vardiya ata | Shifts |
| Bordro prim/kesinti | Payroll extras |
| Sude'den yoneticilere talep | Employee→manager fan-out |
| Inbox 1 onay / 1 red / 3 bekleyen | Manager decisions |

## Hard rules (from production mistakes)

1. **Bordrolarim odeme talebi** ≠ `PayrollDisputeRequest`. Use `EmployeePaymentRequest` + `UnitPositionPaymentFlowStep`.
2. After payroll experiments, restore `UnitPayrollFlowStep` to the correct approver if changed.
3. Management doc **send** = `POST /api/EmployeeOtherDocument/management` as **multipart** with `files` (JSON body → **415**).
4. Management doc **request** = `POST /api/ManagementDocumentRequest` with `employeeFieldId` + `managementDocumentRequestStatus: 1`.
5. Competency matrix = **position × competency expectedLevel (1–5)** via `bulk-upsert`, not per-user scores.
6. Appeals need review status **Approved (6)** or **Calibrated (7)**; finalize calibration first; submit as **review owner**.
7. `by-position` lists are visibility-scoped; verify with `employee/{id}/all` when counts look short.
8. Do not confuse personal `EmployeeDocumentRequest` (employee→manager) with management `ManagementDocumentRequest`.

## Verification

For each seeded area, print before/after counts from the same list endpoints the UI uses. Prefer “≥ N per employee/position” over global totals alone.

## Output to user

Short Turkish summary: what was filled, counts, any scopes that could not appear in `by-position` due to approval flow.

## References

- Module steps & payloads: [playbooks.md](playbooks.md)
- Endpoints / enums / IDs: [reference.md](reference.md)
