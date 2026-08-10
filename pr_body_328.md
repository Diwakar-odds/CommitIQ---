## Summary
Closes #328
This PR adds a backend endpoint and frontend button to export the repository's health score history (date, complexity, churn, score) as a CSV file.

## Changes
- Created \/api/repos/{repo_id}/timeline/export\ in \ackend/features/repo_ingestion/router.py\ to generate and return a CSV file with the timeline data.
- Created \exportTimelineCSV\ helper in \rontend/src/lib/api.ts\ to fetch and trigger download of the CSV Blob.
- Added \onExport\ prop to \HealthTimelineProps\ and rendered a 'CSV' download button in \HealthTimeline.tsx\.
- Wired up the \onExport\ callback in \DashboardPage.tsx\.

## Acceptance Criteria
- [x] Backend helper formats timeline data as CSV and exposes download endpoint.
- [x] CSV export button added to the health timeline.

## Quality Checklist
- [x] UI looks correct and responsive.
- [x] Linter and typechecks pass.
