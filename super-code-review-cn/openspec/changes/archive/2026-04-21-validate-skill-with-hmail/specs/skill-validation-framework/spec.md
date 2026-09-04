## ADDED Requirements

### Requirement: Test case selection criteria
The validation framework SHALL select test commits from the target project covering 6 dimensions: diff size, change type, complexity, concurrency/security, module count, and commit quality.

#### Scenario: Select diverse commits
- **WHEN** analyzing 300 recent commits from hmail-all
- **THEN** the framework selects exactly 8 commits covering: 1-line fix, security fix, concurrency bug, large feature, state machine fix, refactor, cross-module feature, and SQL performance optimization

#### Scenario: Each test case has metadata
- **WHEN** a commit is selected
- **THEN** it SHALL have recorded: commit_id, diff_stats, change_type, complexity, expected_findings, and test_priority

### Requirement: Validation execution flow
The validation framework SHALL execute the skill's complete workflow (Phase 0-5) for each test commit against the target project.

#### Scenario: Execute review for single commit
- **WHEN** running validation for commit X
- **THEN** the system runs `super-code-review-cn` with `X^..X` as source/target in the hmail-all project directory
- **AND** captures the full review report as output

#### Scenario: Handle execution failures
- **WHEN** a review execution fails (e.g., git error, timeout)
- **THEN** the framework SHALL record the failure reason and continue with next test case

### Requirement: Evaluation dimensions
The validation framework SHALL evaluate each review result across 5 dimensions: miss rate, false positive rate, report completeness, agent coverage, and token efficiency.

#### Scenario: Calculate miss rate
- **WHEN** a known bug exists in the commit
- **THEN** the evaluation SHALL check if the review report detected it
- **AND** calculate miss_rate = undetected_bugs / total_known_bugs

#### Scenario: Calculate false positive rate
- **WHEN** the review report flags issues
- **THEN** the evaluation SHALL assess each issue's validity against the actual code change
- **AND** calculate fp_rate = invalid_issues / total_flagged_issues
