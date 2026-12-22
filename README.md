# HEXAGON Red Team — Linux Operator Evidence Collection & Integrity Verification

> **Status:** Completed — Guided Technical Pass  
> **Environment:** Ubuntu Operator VM (`hx-operator`)  
> **Scope:** Authorized Local Operations  
> **Category:** Reporting & Evidence Integrity  
> **Difficulty:** Intermediate  
> **Completed:** 2026-12-21  

---

## Overview

This lab documents a structured Linux operator workflow for controlled command execution, evidence collection, integrity verification, and evidence package review.

The exercise was completed across two documented runs within a personally owned and authorized virtual environment.

The primary focus was not simply executing Linux commands, but establishing a reproducible procedure in which operational results are captured, organized, verified, and reviewed against defined expectations.

Technical execution was completed with instructional assistance. Independent reconstruction of the entire workflow has not yet been demonstrated.

## Objective

Establish and validate an evidence collection workflow that separates command execution from evidence integrity and review.

The exercise follows this operational sequence:

```text
Controlled workspace preparation
             ↓
Constrained command execution
             ↓
Output and metadata capture
             ↓
Evidence structure validation
             ↓
SHA-256 manifest and size inventory
             ↓
Evidence package seal generation
             ↓
Separate-shell verification
             ↓
Review and handoff assessment
```

## Scope and Environment

| Item | Value |
|---|---|
| Operator Host | `hx-operator` |
| Operating System | Ubuntu Linux |
| Virtualization | Oracle VirtualBox |
| Shell | Bash |
| Integrity Algorithm | SHA-256 |
| Execution Scope | Local, authorized operations |
| Review Environment | Separate shell, same local user account |
| External Targets | None |

All operations were restricted to the controlled Operator VM. No unauthorized access or third-party infrastructure was involved.

---

## Evidence Collection Model

Each run produced a dedicated evidence package containing 13 payload files.

```text
work.<run-id>/
├── payload/
│   ├── budget.txt
│   ├── command.txt
│   ├── end_utc.txt
│   ├── executable.txt
│   ├── host.txt
│   ├── identity.txt
│   ├── pwd.txt
│   ├── run_id.txt
│   ├── start_utc.txt
│   ├── status.txt
│   ├── stderr.raw
│   ├── stdout.raw
│   └── wrapper.status
├── manifest.sha256
├── sizes.tsv
└── seal.sha256
```

The package separates execution metadata, standard output, standard error, recorded status, and integrity records.

A restrictive `umask 077` was used to limit access to newly created evidence files and directories.

Review artifacts were generated in a separate scratch workspace rather than inside the original evidence package.

---

## Technical Methodology

### 1. Controlled Execution

Authorized local commands were executed under defined time and resource limits using `timeout` and `prlimit`.

Output streams, execution context, UTC timestamps, and recorded exit status were preserved as separate artifacts.

The capture interval was not treated as an exact measurement of command runtime.

### 2. Evidence Structure Validation

The evidence package was inspected for:

- File permissions and directory structure
- Unexpected filesystem object types
- Unexpected nested directories
- Regular files with multiple hard links
- Required evidence artifacts

These checks complement checksum verification by examining the structure of the package.

### 3. Integrity Manifest Generation

The captured files were hashed using a filename-safe, deterministically ordered pipeline.

```bash
find . -type f -print0 |
    LC_ALL=C sort -z |
    xargs -0 -r sha256sum
```

The pipeline was executed from the payload directory. Its output was stored outside the payload.

A separate file size inventory was generated, and both integrity records were covered by a SHA-256 seal.

### 4. Evidence Review

The review workflow included:

- Verification of the evidence seal
- Verification of recorded payload checksums
- Regeneration of the checksum manifest
- Regeneration of the file size inventory
- Byte-by-byte comparison of regenerated and original records
- Review of execution status and package completeness

The separate review workspace preserved the original evidence file contents.

---

## Evidence

### Evidence 01 — Baseline Evidence Verification

![Baseline evidence package and SHA-256 verification](evidence/01-baseline-evidence-verification.webp)

The baseline run demonstrates the evidence package structure, restrictive permissions, successful seal verification, and matching SHA-256 checksums for all 13 payload files.

---

### Evidence 02 — Repeat-Run Checksum Verification

![Successful repeat-run checksum verification](evidence/02-repeat-run-checksum-verification.webp)

Both integrity records and all 13 payload files passed checksum verification during the repeat run.

Both verification commands returned exit status zero.

---

### Evidence 03 — Evidence Inventory Comparison

![Regenerated checksum manifest and file size inventory comparison](evidence/03-evidence-inventory-comparison.webp)

The checksum manifest and file size inventory were regenerated in a separate review workspace.

A syntax error caused by omitting the leading hyphen in `-printf` was identified and corrected.

Both final comparisons returned:

```text
MANIFEST_CMP_STATUS=0
SIZES_CMP_STATUS=0
```

The troubleshooting sequence is intentionally preserved as part of the laboratory record.

---

### Evidence 04 — Final Review Report

![Final evidence review report](evidence/04-final-review-report.webp)

The final repeat-run review recorded:

```text
REVIEW_RESULT=PASS
SEAL_CHECK=PASS
MANIFEST_CHECK=PASS
MANIFEST_CMP_STATUS=0
SIZES_CMP_STATUS=0
OBJECT_CHECK=PASS
HARDLINK_CHECK=PASS
NESTED_DIRECTORY_CHECK=PASS
PAYLOAD_FILES=13
ACTION_VERDICT=SUCCESS
CAPTURE_VERDICT=COMPLETE
CLEANUP_VERDICT=NOT_APPLICABLE
DISCREPANCIES=NONE_IN_FINAL_PACKAGE
```

The review also explicitly recorded its operational limitations.

---

## Results

| Validation | Baseline Run | Repeat Run |
|---|---|---|
| Payload Files | 13 | 13 |
| SHA-256 Checksum Verification | PASS | PASS |
| Evidence Seal Verification | PASS | PASS |
| Manifest Comparison | MATCH | MATCH |
| File Size Inventory Comparison | MATCH | MATCH |
| Technical Review | PASS | PASS |

Both documented runs completed successfully at the technical level.

The final repeat-run review recorded complete evidence capture and no discrepancies in the final package.

---

## Risk Analysis and Limitations

The primary risks identified during the exercise were:

- Command execution outside the designated workspace
- Incomplete evidence capture
- Incorrect filesystem permissions
- Accidental evidence modification
- Pipeline failures masking incomplete results
- Reliance on locally stored integrity references

SHA-256 verification establishes whether file contents match a recorded integrity reference.

It does not independently prove historical authenticity, authorship, or provenance.

The review was performed on the same host under the same local user account. No external trust anchor or independent reviewer was involved.

The repeat-run wrapper status was manually recorded from immediate terminal output.

The screenshots document the observed execution and review results. This repository does not include the complete original evidence packages for independent revalidation.

---

## Learning and Operator Assessment

The exercise reinforced several important operational principles:

- Successful command execution is not equivalent to valid evidence.
- Checksum verification alone does not establish inventory completeness.
- Pipeline return statuses must be interpreted correctly.
- Review operations should be separated from original evidence.
- Technical conclusions must remain within the limits of the available evidence.

The workflow required assistance with complex Bash syntax, command composition, and technical English documentation.

Troubleshooting and successful correction are part of the demonstrated learning process. Technical completion is not presented as independent operator mastery.

Independent reconstruction and application in a changed context remain future development objectives.

---

## Final Status

| Assessment | Result |
|---|---|
| Technical Execution | **SUCCESS** |
| Documented Runs | **2** |
| Evidence Integrity Review | **PASS** |
| Portfolio Documentation | **COMPLETE** |
| Learning State | **GUIDED TECHNICAL PASS** |
| Independent Full Reconstruction | **NOT DEMONSTRATED** |

## Ethical and Legal Notice

This laboratory was conducted exclusively for authorized security training and professional skill development within a personally owned, controlled environment.

No unauthorized access, external targeting, or third-party data collection was performed.

---

**HEXAGON Red Team — Operator Development Record**
