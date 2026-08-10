Hi @eshaanag! 

I've added the 'Reset Filters' button to the dashboard time range component as requested in #324.

**Technical Implementation:**
- Modified \rontend/src/components/TimeRangeSelector.tsx\ to accept an \onReset\ callback and display a reset button conditionally if filters are active.
- Handled the \onReset\ callback in \DashboardPage.tsx\ to reset state to defaults.

**ECSoC26 Label Request:**
This PR introduces a user interface enhancement to the dashboard. This qualifies as Level 2 (UI/UX / Feature).

Could you please review and assign the following labels if appropriate?
- \ECSoC26\`n- \Level 2\`n- \good-ui\`n- \good-pr\`n
Thank you!
