# Course Quality Assurance Framework

## Overview

The quality assurance framework establishes a standardised validation process for Canvas LMS courses before their release to students.

It ensures that academic content, technical configurations, Blueprint associations, assessments, integrations and student access are reviewed consistently across multiple teaching periods.

## Objectives

* Establish consistent course readiness standards.
* Prevent incorrect Blueprint associations and configuration errors.
* Maintain academic and technical quality.
* Define clear ownership of validation activities.
* Reduce incidents following course publication.
* Establish a foundation for automated quality assurance.

## Quality Assurance Checklist

| ID | Check | Validation requirements | Owner |
| :--- | :--- | :--- | :--- |
| QA01 | Academic approval | Teaching content and assessments reviewed and approved | Academic Staff |
| QA02 | Learning content | Pages, modules, videos and other learning resources validated | Learning Designer |
| QA03 | Assessments | Instructions, rubrics, dates and marks verified | Academic Staff and Learning Designer |
| QA04 | Course name | Subject, delivery duration, teaching period and year verified | Digital Learning Coordinator |
| QA05 | Blueprint versioning | Correct Blueprint association, approved version and content locks verified | Digital Learning Coordinator |
| QA06 | Synchronisation | Synchronisation completion, technical issues and consistency between Blueprint and live content reviewed | Digital Learning Coordinator |
| QA07 | Permissions | Correct teaching staff and course roles assigned | Digital Learning Coordinator |
| QA08 | Integration | LTI tools, external links and integrations tested | Digital Learning Coordinator |
| QA09 | Student access | Publication settings, participation dates, viewing restrictions and student access tested | Digital Learning Coordinator and IT Support |
| QA10 | Final readiness | All mandatory checks passed, critical issues resolved and launch approved | Learning Design Team |

## Validation Status

| Status | Description |
| :--- | :--- |
| To do | Validation has not commenced |
| In progress | Validation is currently underway |
| Passed | Validation requirements have been satisfied |
| Failed | Validation identified an issue requiring remediation |
| Blocked | Validation cannot proceed due to an unresolved dependency |
| Not applicable | Validation is not required for this course, with justification recorded |

## Release Criteria

A course may proceed to publication when:

* All applicable mandatory quality assurance checks have passed.
* Critical academic and technical issues have been resolved.
* Blueprint associations and synchronisation results have been validated.
* Academic and operational approvals have been obtained.
* Publication settings and expected student access have been validated.

Actual student access must be verified following publication.

## Evidence and Accountability

Each completed validation activity should record:

* Course identifier
* Quality assurance check identifier
* Validation result
* Responsible reviewer
* Validation date
* Supporting evidence
* Outstanding issues and remediation actions

This provides traceability and supports operational reporting, incident investigations and continuous improvement.

## Future Automation

Where technically feasible, quality assurance checks will be automated using the Canvas REST API.

Automated validation will complement rather than replace academic review, functional testing and human approval.

## Implementation Status

The framework currently represents a proposed operational standard. Automated validation, centralised reporting and integration with course release workflows will be developed in subsequent project phases.