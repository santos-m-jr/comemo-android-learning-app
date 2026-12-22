# Verification and validation

## Test strategy

The original project planned and documented several levels of testing:

| Test level | Purpose |
|---|---|
| Unit testing | Check individual code units or behaviours in isolation |
| Integration testing | Check interactions between connected application components and Firebase-backed services |
| System testing | Check the integrated application against its specified requirements |
| Acceptance testing | Check whether the delivered application meets user expectations |
| Usability testing | Gather feedback on clarity and ease of use |

Testing was intended to take place iteratively alongside development sprints. The original report includes test cases and results for unit, integration and system verification, as well as acceptance and usability validation.

## Reported validation context

The original report records acceptance and usability testing with two users. It also reports that 21 of 28 specified requirements were implemented and that seven were not taken forward. These are historical results from the university project report; they should not be interpreted as results from a fresh test run of the code in this repository.

## Current repository status

The repository includes the original test scaffolding under `app/src/test` and `app/src/androidTest`. No claim is made here that a complete automated regression suite exists or that the project has been executed successfully against current Android/Firebase versions.

Before treating this project as maintained software, a new verification pass should:

1. Restore a correctly configured Firebase development environment.
2. Resolve and document current Gradle/Android SDK compatibility.
3. Build and launch on a current emulator/device.
4. Add repeatable tests for authentication, profile updates, learning navigation and quiz scoring.
5. Verify Firebase database and storage rules using test accounts.
6. Record device/OS versions, test inputs, expected outcomes, actual outcomes and defects.

## Historical vs current evidence

The methods and historical results above are summarised from the original project report. The recommended re-test steps are forward-looking portfolio guidance and have not yet been performed.