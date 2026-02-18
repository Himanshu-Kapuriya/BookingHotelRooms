# Dual Life Science — Cell Counter Software
## Technical Understanding, Solution Architecture & Proposal Draft

## 1) Requirement Understanding
Dual Life Science requires a **custom-built Windows desktop software** that works in **fully offline mode**, integrates directly with a Cell Counter instrument, and supports secure, multi-user laboratory workflow.

This means the software must:
- Read test output from instrument interfaces (USB/LAN/RS232).
- Convert raw instrument payload into readable hematology parameters.
- Manage patient/sample registration and history.
- Enforce role-based approval workflow (Technician → Supervisor → Admin).
- Generate printable/exportable reports (PDF/Excel/CSV).
- Preserve immutable audit logs.
- Support backup/restore and long-term retention.
- Run on Windows 10/11 without dependency on ERP or internet services.

---

## 2) Recommended Application Type (Best Fit for Offline Windows)
### Primary recommendation
- **.NET 8 WPF desktop application** (or WinForms if legacy UI preference exists).

### Why this fit
- Strong native Windows integration (serial ports, USB, local print, file system).
- Good performance for <3s result display target.
- Excellent support for offline deployment.
- Easier driver and instrument communication integration than browser-first apps.

---

## 3) Proposed High-Level Architecture
```text
┌───────────────────────────────────────────────────────────────────────┐
│                        Windows Desktop Client                         │
│  (WPF UI, validation workflow, reports, QC charts, admin settings)   │
└───────────────┬───────────────────────────────┬───────────────────────┘
                │                               │
      ┌─────────▼─────────┐            ┌────────▼─────────┐
      │ Instrument Adapter │            │ Security Services │
      │ USB/LAN/RS232      │            │ Auth/RBAC/Audit   │
      │ Auto-detection     │            │ Password policy   │
      │ Retry/error events │            │ Immutable logs    │
      └─────────┬─────────┘            └────────┬─────────┘
                │                               │
                └───────────────┬───────────────┘
                                ▼
                    ┌─────────────────────────┐
                    │ Local Relational DB     │
                    │ SQL Server Express/     │
                    │ PostgreSQL local        │
                    │ Encrypted backups       │
                    └─────────────────────────┘
```

---

## 4) Module-Wise Functional Design

## 4.1 Instrument Connectivity Module
- Support transport adapters:
  - USB (including virtual COM if exposed by device driver)
  - LAN (TCP socket protocol)
  - RS232 (serial)
- Features:
  - Auto-detect connected instrument.
  - Device heartbeat + disconnection alert.
  - Automatic data fetch when test completes.
  - Mapping of Instrument ID.
  - Communication retries and error notifications.
  - Message parser to transform raw payload → validated parameters.

## 4.2 Sample & Patient Management Module
- Registration fields:
  - Auto/Manual Sample ID, Patient Name, Age, Gender, Doctor, Department,
    Test Date, Operator, Remarks.
- Search/filter:
  - Sample ID, Patient Name, Date Range, Operator, value-based parameter filters.

## 4.3 Cell Parameter Engine
- Parameter support:
  - WBC, RBC, Platelets, Hemoglobin (if available), Hematocrit,
    MCV, MCH, MCHC, plus instrument-specific extensions.
- Reference range management:
  - Editable ranges by age group (Adult/Pediatric).
  - High/Low abnormal flags.

## 4.4 Counting Modes & Configuration
- Whole Blood, Diluted, Manual Override, Calibration, QC.
- Role-controlled settings update.

## 4.5 Calibration Module
- Multi-level calibration input.
- Calibration history.
- Expiry date tracking and proactive alerts.
- Automatic test lock on calibration expiry.
- Admin override with reason capture in audit trail.

## 4.6 Quality Control (QC) Module
- QC sample runs and history.
- Trend charts (Levey-Jennings style possible).
- Auto statistics: Mean, SD, CV%.
- Exportable QC report.

## 4.7 Result Validation Workflow
- Technician:
  - Acquire/run test, save draft report.
- Supervisor:
  - Validate/approve, report becomes locked.
- Admin:
  - Unlock with password + mandatory reason logging.

## 4.8 Reporting Module
- Report contents:
  - Lab logo/info, patient/sample data, parameter table, reference ranges,
    abnormal flags, technician/approver names, date-time, optional digital signature.
- Export formats:
  - PDF, Excel, CSV.
- Optional:
  - QR code for report authenticity.

## 4.9 Security & Audit Module
- Role-based access control (RBAC).
- Password complexity + expiry policy.
- Audit of all create/update/approve/unlock/config actions.
- Audit records append-only (no delete UI/API).

## 4.10 Backup & Restore
- Daily scheduled automatic backup.
- Manual backup anytime.
- Backup to external drive path.
- Encrypted backup package.
- Guided restore wizard.

---

## 5) Database Recommendation
Use **SQL Server Express (Local or LAN instance)** for ease in Windows labs.

Core tables (illustrative):
- Users, Roles, UserRoles
- Instruments, InstrumentConnections
- Patients, Samples, TestRuns, TestResults
- ReferenceRanges
- Calibrations, CalibrationEvents
- QCResults, QCStatistics
- Reports
- AuditLogs (append-only)
- BackupHistory

Data retention strategy:
- Keep full test records for 10+ years.
- Index by SampleID, PatientName, TestDate.

---

## 6) Performance & Reliability Targets
- Result availability after acquisition: **< 3 seconds** target.
- Must operate without internet.
- Graceful recovery after power interruption.
- Local transaction logging to prevent partial/dirty saves.

---

## 7) Deployment Model
- Installer: signed `.msi` package.
- Includes:
  - Application binaries
  - Required runtime
  - Instrument communication service
  - Database initialization/migration scripts
- Modes:
  - Single-PC standalone.
  - Optional LAN multi-user (shared DB on local server).

---

## 8) Project Delivery Phases (Suggested)
1. Requirement finalization + instrument protocol study
2. UI/UX prototypes + DB schema freeze
3. Instrument integration + core modules
4. QC/calibration/reporting + audit
5. Validation workflow + hardening
6. UAT with real instrument data
7. Deployment, training, go-live support

Estimated timeline: **14–20 weeks** (depends on instrument protocol clarity and UAT cycles).

---

## 9) Commercial Proposal Template (Fillable)
Use this structure while sharing quotation:

| Cost Head | Amount (INR) | Notes |
|---|---:|---|
| Software Development Cost | TBD | End-to-end module development |
| Instrument Integration Cost | TBD | USB/LAN/RS232 + parser |
| Installation Charges | TBD | On-site/remote deployment |
| Training Charges | TBD | Technician + Supervisor + Admin |
| Annual Maintenance (AMC) | TBD | Mention inclusions & SLA |
| Upgrade Charges | TBD | Major/minor version policy |
| GST | Extra | As applicable |

Commercial notes to include:
- Payment milestones by phase.
- Warranty (minimum 12 months).
- Response & resolution SLA.
- Data confidentiality and IP ownership terms.

---

## 10) Key Risks & Mitigation
- **Instrument protocol ambiguity** → Early protocol workshop + sample packet capture.
- **Driver instability** → Certified drivers + reconnection logic.
- **Workflow mismatch** → Pilot UAT with real lab scenarios.
- **Data loss risk** → Auto backup + restore drill.

---

## 11) Explicit Declaration Draft (Vendor)
We confirm:
1. Complete understanding of Dual Life Science requirement.
2. Delivery of custom-built standalone Cell Counter software.
3. Full confidentiality of all data and workflows.
4. No hidden third-party dependency that blocks operations.
5. Commitment to agreed project timeline and support terms.

---

## 12) Next Step Checklist Before Development Start
- Confirm instrument protocol documents (command-response format).
- Confirm report template branding fields.
- Confirm role names and password policy details.
- Confirm reference range master sheet.
- Confirm on-site vs remote deployment preference.
- Confirm number of concurrent users and lab locations.

