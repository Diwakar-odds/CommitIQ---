Hi @eshaanag! 

I've implemented the CSV export for the repository's health score history as requested in #328.

**Technical Implementation:**
- Created a new backend endpoint \/api/repos/{repo_id}/timeline/export\ in \ackend/features/repo_ingestion/router.py\ that formats the timeline data as a CSV file.
- Created \exportTimelineCSV\ helper in \rontend/src/lib/api.ts\ to fetch the CSV Blob and trigger a download.
- Added an \onExport\ callback prop to \HealthTimelineProps\ and rendered a 'CSV' download button in \HealthTimeline.tsx\.
- Wired up the export callback in \DashboardPage.tsx\.

**ECSoC26 Label Request:**
This PR introduces a full-stack feature involving a new backend endpoint for data export and frontend integration. This qualifies as Level 3 (Core/Architecture/Performance).

Could you please review and assign the following labels if appropriate?
- \ECSoC26\`n- \Level 3\`n- \good-backend\`n- \good-pr\`n
Thank you!
