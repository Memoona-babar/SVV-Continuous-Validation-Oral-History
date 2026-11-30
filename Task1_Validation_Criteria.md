
# Task 1: Software Quality Validation Criteria

## Introduction
Software quality validation criteria are used to check whether a software system works correctly and meets its requirements. For the Digital Oral History Archive, different quality attributes are selected to ensure that interviews are stored, managed, and published safely.

## Validation Criteria

| Quality Attribute | Validation Criterion | Expected Result |
|---|---|---|
| Functional Correctness | Check whether an interview can only be published after the interviewee's permission is approved. | The system should publish an interview only when valid permission is available. |
| Security | Check whether private interviews are hidden from public search results. | Private interviews should not appear in public search results. |
| Reliability | Check whether the system rejects incomplete interview information. | The system should reject incomplete records and display an error message. |
| Performance | Check the time required to search 10,000 interview records. | Search results should be displayed within 2 seconds. |
| Maintainability | Check the source code using an automated static code analysis tool. | The code should have no critical errors or high-severity issues. |
| Usability | Check whether users receive clear error messages when required information is missing. | The system should display understandable messages to guide users. |
| Functional Correctness | Check whether approved interviews can be stored and retrieved correctly. | The system should save and retrieve interview records without data loss. |

## Conclusion
These validation criteria will help ensure that the Digital Oral History Archive works correctly, protects private information, provides fast search results, and remains easy to maintain and use.
