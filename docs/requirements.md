
# DataMan Module 5 Traceability

## Product slice

Two-attempt answer flow.

## Requirement

Students should be able to answer a practice question and receive
feedback while following the two-attempt limit.

## User story

As a student, I want two opportunities to answer a practice
question so that I can learn from an incorrect answer.

## Acceptance criterion AC-M4-01

Reconstructed from available Module 4 carry-forward evidence:

- A correct answer completes the question.
- An incorrect first answer allows one more attempt.
- An incorrect second answer reveals the correct answer.
- Progress is preserved between requests.
- The two-attempt rule is enforced in reusable business logic.


## Extended Feature: Memory Bank

### Source Evidence

This feature carries forward the Module 4 Memory Bank work,
including MAX_SET_SIZE and the SetFull capacity rule.

### User Story

As a student, I want to save practice problems in a Memory
Bank so that I can keep track of problems I want to practice.

### Acceptance Criterion AC-M5-02

- A student can add a problem using its problem ID.
- The Memory Bank accepts a maximum of 10 problems.
- An attempt to add an eleventh problem is rejected.
- Rejected additions do not change existing saved problems.
- Saved problems remain available after an application restart.

### Implementation Question

Can the Memory Bank capacity rule be added to the existing
Flask application while keeping business logic separate
from Flask routes and JSON storage?
