# ui-compare

## 0.1.1

### Patch Changes

- When Chromium is missing, the error names the command that installs it for the Playwright that ui-compare depends on, such as `node ".../node_modules/playwright/cli.js" install chromium`, instead of `npx playwright install chromium`, which can fetch another Playwright whose Chromium build does not match.

- While the Claude Code pane is showing a run, `ui-compare after` still writes `report.html`, so the report can be attached to a pull request from Claude Code Desktop too. The `Report:` line gives its path and adds `(also shown in the ui-compare pane in Claude Code)`.

## 0.1.0

### Minor Changes

- `ui-compare after` writes `review.json`, with its pictures cut into strips under `review/`, for the Claude Code pane, and skips `report.html` while the ui-compare plugin runs in an attached Claude Code Desktop app.

- Targets get human names, and the report speaks in them. Name a target at `before` as `name=target`, such as `"Pricing page=http://localhost:5173/pricing"` or `--story "Button=src/components/Button.stories.tsx"` for one component. The CLI output, `report.html` and the pane show that name; an unnamed page shows its title, or its path when it has none or shares it, and an unnamed component the last segment of its title. An unnamed target shown like another one gets a longer label, such as `a.test/settings`, `dist/index.html` or `Example/Button`. `review.json` keeps the full URL or component title in `screen.target`. The report's wording no longer uses internal terms such as screens, noise or skipped, and shows the run id only in the page title.

- First release: `ui-compare before` captures URLs, HTML files and Storybook stories, and `ui-compare after <id>` captures them again and compares them in a self-contained HTML report and a summary.json.
