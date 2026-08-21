# Assessing Individual Contributions Using GitHub Metrics

An Honours thesis investigating whether GitHub activity can provide useful evidence for evaluating individual contributions in team-based software engineering projects.

This research was completed at the **University of British Columbia Okanagan** and analyzes GitHub activity from the 2024–2025 Software Engineering Capstone cohort.

## Research Question

Team-based software projects are typically graded as a group, but individual contribution can vary significantly within the same team.

This study asks:

> To what extent can GitHub activity be used to measure individual contributions in Capstone software engineering projects, and how closely do those metrics align with existing course assessments?

The goal is not to replace instructor or peer evaluation, but to determine whether repository activity can provide an additional quantitative signal for identifying contribution patterns and unusual team dynamics.

## Dataset

The study covers the full eight-month Capstone project period from September 2024 to April 2025.

* **126 students**
* **27 project teams**
* **41,262 GitHub activity records**
* **14,046 comments and reviews**
* **17,170 commits**
* **4,501 pull requests**

GitHub activity was collected through the GitHub REST API and organized into three dimensions of individual contribution.

## Metrics

### Consistency

Measures how regularly a student participates throughout the project.

Signals include active days, commits, communication activity, and project-management activity.

### Communication

Measures participation in collaborative development activities such as pull-request reviews, comments, issue discussions, and review initiative.

### Contribution

Measures technical work represented by merged pull requests, including code changes, files modified, and testing contributions.

Before analysis, extreme pull-request values caused by dependency folders, generated files, or unusually large merges were filtered using Median Absolute Deviation.

## Analysis

Each category was converted into a normalized student-level score.

Metric weights were explored using grid search, and the resulting scores were compared with the most closely related course grade components using:

* Pearson correlation
* Spearman rank correlation
* curve fitting

The analysis also compared contribution patterns across different Capstone project groups.

## Results

| Metric            | Related Assessment                   |   Pearson |  Spearman |
| ----------------- | ------------------------------------ | --------: | --------: |
| **Contribution**  | Feature + Test Grade                 | **0.657** | **0.711** |
| **Communication** | Code Review Grade                    | **0.586** | **0.707** |
| **Consistency**   | Log, Participation + Peer Evaluation | **0.495** | **0.480** |

The Contribution Score showed the strongest relationship with technical course performance, while Communication also showed a strong relationship with code-review assessment.

Across all three metrics, a sigmoid curve provided the best fit, suggesting diminishing returns between GitHub activity and course performance.

## Conclusion

GitHub activity does not capture every form of contribution. Activities such as design work, meetings, pair programming, and offline coordination may not appear in repository history.

However, the results suggest that GitHub metrics can provide a useful supplementary signal for evaluating relative student contribution, particularly in large team-based software engineering courses.

Such metrics could help teaching staff identify students or teams that may require closer review while keeping instructor and peer evaluation as the primary assessment methods.

## Research Materials

* [Thesis Paper](./thesis.pdf)
* [Thesis Presentation](https://pitch.com/v/assessing-individual-contributions-in-the-capstone-software-engineering-class-using-github-metrics-q7y9at/2becb9d0-515d-4feb-b649-846379adb9d6)

## Repository Scope

This repository contains the written research outputs for the Honours thesis.

The underlying student data is not included because it contains course-specific academic and GitHub activity records that are not available for public redistribution.
