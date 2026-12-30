# 03 – Security Testing and Validation

## 1. Purpose

This document records how selected security configurations are checked during the practical exercises supporting the FinRetail security architecture project.

The aim is to confirm whether each tested configuration behaves as expected and identify any areas requiring further work.

## 2. Practical Validation Records

| ID | Area | What Was Checked | Recorded Outcome |
|---|---|---|---|
| TV-01 | Microsoft Entra ID | User accounts and security group configuration | Completed in training lab |
| TV-02 | Conditional Access | Policy configuration and report-only setting | Configured in training lab; enforcement not tested |
| TV-03 | Defender for Endpoint | Windows device onboarding | Successful onboarding reported in training lab |
| TV-04 | Defender Antivirus | Antivirus and real-time protection status | Protection settings reported as enabled |
| TV-05 | Attack Surface Reduction | Endpoint protection and ASR policy settings | Practical exercise completed in training lab |
| TV-06 | Security Monitoring | Review of Azure Activity events and storage write detection | Microsoft Sentinel practical validation completed in training lab |
| TV-07 | Azure Security | Azure Storage security settings and storage access validation | Practical validation completed in training lab |

## 3. How Results Are Recorded

Each practical test should include:

- **Test ID:** A unique reference for the activity.
- **Date:** When the test was performed.
- **Environment:** The training environment or lab used.
- **Objective:** What the test is intended to check.
- **Expected outcome:** What should happen if the configuration works correctly.
- **Observed outcome:** What actually happened during the exercise.
- **Evidence:** Screenshot or other supporting record.
- **Follow-up:** Any issue or additional testing required.

## 4. Validation Status

The following status descriptions are used throughout this project:

| Status | Description |
|---|---|
| PASS | The observed result matches the expected result |
| FAIL | The test did not produce the expected result |
| PARTIAL | Some checks were completed, but further testing is needed |
| SIMULATED | The result was demonstrated using a simulation or synthetic data |
| DEFERRED | Testing has been postponed because of a lab or access limitation |
| PENDING | The test has not yet been performed |

## 5. Evidence Management

Practical evidence should be saved in the project's screenshots folder.

Evidence must be reviewed before uploading to GitHub to ensure that it does not contain:

- Passwords or access keys.
- Personal or customer information.
- Tenant identifiers or other sensitive account details.
- Unnecessary system or environment information.

Each screenshot should have a clear filename and relate to a specific practical activity.

## 6. Testing Limitations

The validation activities are performed in controlled training environments.

A successful lab configuration does not confirm that the same control is deployed or operating effectively across FinRetail.

Some proposed security controls still require practical testing. Results should only be marked as passed when supporting evidence is available.

## 7. Next Steps

Further validation should include:

- Testing access policies with suitable test accounts.
- Reviewing endpoint alerts and protection events.
- Exploring additional security event investigation.
- Reviewing Azure resource access configurations.
- Recording issues and recommending corrective actions.

Testing should continue as suitable training environments and resources become available.
