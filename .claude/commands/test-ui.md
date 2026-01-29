Perform visual and interactive testing of the Super Heroes UI using the Playwright MCP server.

## Input

`$ARGUMENTS` can be:
- Empty - Run the default smoke test suite
- A feature description (e.g., `fight history table`, `hero refresh button`)
- A specific test scenario (e.g., `click FIGHT and verify winner is displayed`)

## Prerequisites

The UI dev server must be running on `http://localhost:3000`. If it's not running, prompt the user to start it with:
```bash
cd ui-super-heroes/src/main/webui && npm start
```

Or use `/start-local` to start the full backend stack and then `npm start` for the UI.

## Steps

1. **Check dev server** - Verify `http://localhost:3000` is accessible using Playwright MCP's `browser_navigate` tool. If the page doesn't load, tell the user to start the dev server and stop.

2. **Determine test scope**:
   - If `$ARGUMENTS` is empty, run the **full smoke test suite** (see below)
   - If a feature is specified, design targeted tests for that feature
   - If a specific scenario is given, execute that scenario

3. **Execute tests** using Playwright MCP tools:
   - `browser_navigate` - Navigate to the app
   - `browser_snapshot` - Take accessibility snapshots to verify content
   - `browser_click` - Click buttons and interactive elements
   - `browser_screenshot` - Take visual screenshots for verification
   - `browser_wait_for` - Wait for elements to appear after interactions

4. **Report results** - For each test, report:
   - Test name and description
   - Pass/Fail status
   - Screenshot (if visual verification)
   - Details of any failures

## Smoke Test Suite

When no arguments are provided, run these tests in order:

### 1. Page Load
- Navigate to `http://localhost:3000`
- Take a screenshot
- Verify "Welcome to Super Heroes Fight!" heading is visible
- Verify hero and villain cards are displayed

### 2. Fighter Cards
- Verify hero card shows name, level, powers, and image
- Verify villain card shows name, level, powers, and image
- Verify location card is displayed between fighters

### 3. New Hero Button
- Click the "NEW HERO" button
- Wait for content to update
- Take a screenshot
- Verify hero card content has changed (or at least that the page didn't error)

### 4. New Villain Button
- Click the "NEW VILLAIN" button
- Wait for content to update
- Verify villain card content has changed

### 5. New Fighters Button
- Click the "NEW FIGHTERS" button
- Wait for content to update
- Verify both hero and villain cards have updated

### 6. Fight Button
- Click the "FIGHT!" button
- Wait for the fight result to appear
- Take a screenshot
- Verify a winner is announced (hero or villain winner card is highlighted)

### 7. Tab Navigation
- Click the "Fight History" tab
- Take a screenshot
- Verify the fight history table is visible
- Verify table has the expected columns (Id, Fight Date, Winner, Winner Level, Loser, Loser Level, Location)

### 8. Fight History Data
- Verify at least one row exists in the fight history table (from the fight in step 6)
- Verify the row contains the winner and loser names from the previous fight

## Feature-Specific Tests

When a feature is specified in `$ARGUMENTS`, design tests targeting that feature:

- **fight** / **fight button**: Focus on steps 6-8 (fight flow and results)
- **hero** / **new hero**: Focus on step 3 (hero refresh)
- **villain** / **new villain**: Focus on step 4 (villain refresh)
- **fighters** / **new fighters**: Focus on step 5 (both refresh)
- **history** / **fight history** / **table**: Focus on steps 7-8 (history tab and table)
- **tabs** / **navigation**: Focus on step 7 (tab switching)
- **cards** / **fighter cards**: Focus on step 2 (card content)

## Output Format

```
## UI Test Results

### Test Environment
- URL: http://localhost:3000
- Scope: {smoke suite | feature name | custom scenario}

### Results

| # | Test | Status | Notes |
|---|------|--------|-------|
| 1 | Page Load | PASS | Title and cards verified |
| 2 | Fighter Cards | PASS | Hero/villain data displayed |
| 3 | New Hero | PASS | Hero card refreshed |
| ... | ... | ... | ... |

### Summary
- Total: {N} tests
- Passed: {N}
- Failed: {N}

### Screenshots
Screenshots taken at key verification points are displayed inline above.

{If failures}
### Failed Tests Detail
#### {Test Name}
- **Expected:** {what should have happened}
- **Actual:** {what happened}
- **Screenshot:** {screenshot showing the failure}
```

## Error Handling

- **Dev server not running**: "The UI dev server is not accessible at http://localhost:3000. Please start it with: `cd ui-super-heroes/src/main/webui && npm start`"
- **Playwright MCP not connected**: "The Playwright MCP server is not connected. Run `/mcp` to check server status and reconnect."
- **Element not found**: Take a screenshot, report the current page state, and mark the test as failed
- **Timeout**: If an element doesn't appear within 10 seconds, take a screenshot and fail the test

## Important Notes

- Always take screenshots at key verification points for visual confirmation
- Use `browser_snapshot` (accessibility tree) for content verification, not just screenshots
- Wait for page transitions and API responses before asserting
- If the backend services are not running, fight operations will fail - note this in the results
- This command uses Playwright MCP tools, NOT Jest/React Testing Library
