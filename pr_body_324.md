## Summary
Closes #324
This PR adds a 'Reset Filters' button next to the time range presets on the dashboard to allow easily resetting time range filters back to 'All Time'.

## Changes
- Added \onReset\ callback property to \TimeRangeSelector\.
- Added a \Reset\ button in \TimeRangeSelector\ that triggers the reset callback if a custom or non-default date filter is applied.
- Passed \onReset\ handler from \DashboardPage\ to reset state to defaults.

## Acceptance Criteria
- [x] 'Reset' icon button added to \TimeRangeSelector\.
- [x] Resets time range filters and custom dates to default settings.

## Quality Checklist
- [x] UI looks correct and responsive.
- [x] Linter and typechecks pass.
