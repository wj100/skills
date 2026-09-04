## ADDED Requirements

### Requirement: Validation report structure
The validation report SHALL contain per-commit results and an overall assessment with actionable optimization suggestions.

#### Scenario: Per-commit result entry
- **WHEN** a commit review is completed
- **THEN** the report SHALL record: commit_id, commit_message, diff_stats, review_output_summary, detected_issues, missed_issues, false_positives, agent_coverage, and evaluation_score

#### Scenario: Overall assessment
- **WHEN** all 8 commits are reviewed
- **THEN** the report SHALL provide aggregate metrics: overall_miss_rate, overall_fp_rate, avg_report_completeness, and a ranked list of optimization suggestions

### Requirement: Optimization suggestions format
Each optimization suggestion SHALL include: affected_file, change_description, priority (P0-P3), expected_impact, and rationale.

#### Scenario: P0 optimization for missed critical bug
- **WHEN** a security or data-loss bug is not detected
- **THEN** the suggestion SHALL specify which agent (e.g., bug-detector.md) needs updated patterns and what pattern to add

#### Scenario: P2 optimization for excessive false positives
- **WHEN** a specific code pattern consistently triggers false positives
- **THEN** the suggestion SHALL specify the exclusion rule to add to _shared-rules.md
