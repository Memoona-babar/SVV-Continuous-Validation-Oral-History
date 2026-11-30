
# Task 2: Automated Validation Checks

## Introduction
Automated validation checks are used to test the software automatically without manually checking every function. These tests will execute through the CI pipeline whenever developers submit code changes.

## Automated Validation Checks

| Quality Attribute | Automated Validation Check | Expected Result | Actual Result | Pass/Fail |
|---|---|---|---|---|
| Functional Correctness | Run a test to publish an interview without approved permission. | The system should reject the publication request. | Publication was rejected successfully. | Pass |
| Security | Search for private interviews using the public search function. | Private interviews should not appear in search results. | No private interviews were displayed. | Pass |
| Reliability | Submit an interview record with missing required fields. | The system should reject the incomplete record. | The incomplete record was rejected. | Pass |
| Performance | Run a search test on 10,000 interview records and measure response time. | Search results should appear within 2 seconds. | Search completed in 2.5 seconds. | Fail |
| Maintainability | Run an automated static code analysis check on the source code. | No critical errors or high-severity issues should be found. | No critical errors or high-severity issues were found. | Pass |
| Usability | Submit a form without required information and check the displayed error message. | A clear and understandable error message should appear. | A clear error message was displayed. | Pass |
| Functional Correctness | Save an approved interview and retrieve it from the database. | The interview should be saved and retrieved correctly. | The interview was saved and retrieved successfully. | Pass |

## Conclusion
The automated validation checks help identify software problems during development. Most checks passed successfully, but the performance test failed because the search took 2.5 seconds instead of the expected 2 seconds. This issue should be fixed before the software is released.
