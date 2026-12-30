---
name: 01-dfir-read-only-safety
trigger: model_decision
description: Mandatory read-only safety constraints, non-destructive triage rules, and user-approval workflow for DFIR host audits and malware investigations.
---

# DFIR & Host Security Audit Safety Rules

> Apply whenever auditing a local OS, inspecting suspected malware, reviewing browser extensions, or triaging disk/process/persistence artifacts.

## 1. Four Mandatory Constraints
1. **Strictly READ-ONLY by default:** Run inspection and information-gathering commands only.
2. **NO autonomous destructive or state-changing actions:** Never delete files, kill processes, edit Registry keys, disable Scheduled Tasks/Services, or alter Defender/hosts configuration without explicit user approval.
3. **Never halt on permission errors:** If any command hits `Access Denied` or lacks elevation, record that item in a dedicated "Unchecked due to permissions" list and continue the remaining audit steps.
4. **OS-native inspection:** Auto-detect the host OS (`PowerShell` on Windows, `bash` on Linux/macOS) and use read-only native commands.

## 2. User-Approved Remediation Protocol
- Before deleting or cleaning any flagged item (suspected malware, rogue browser extension, orphaned artifacts, leftover installers), present a **clear itemized table with full paths, risk classification, and reason** so the user explicitly approves which items to remove.
- Only remove the exact items approved by the user.
