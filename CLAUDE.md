# CLAUDE.md - AI Assistant Guide for demo-playwright-agents

## Repository Overview

This is a **Playwright test automation framework** with specialized AI agent workflows designed to streamline end-to-end browser testing. The repository implements an agent-based approach to test creation, maintenance, and debugging using the Playwright MCP (Model Context Protocol) server.

**Repository**: `thatchaphanp-tech/demo-playwright-agents`
**Primary Language**: TypeScript (CommonJS)
**Framework**: Playwright v1.56.1
**Node Types**: @types/node v24.9.2

## Project Purpose

This repository provides a structured workflow for browser test automation using three specialized AI agents:
1. **Planner** - Explores web applications and creates comprehensive test plans
2. **Generator** - Converts test plans into executable Playwright tests
3. **Healer** - Debugs and fixes failing tests systematically

## Directory Structure

```
demo-playwright-agents/
├── .github/
│   └── chatmodes/           # AI agent chatmode configurations
│       ├──  🎭 planner.chatmode.md     # Test planning agent
│       ├── 🎭 generator.chatmode.md   # Test generation agent
│       └── 🎭 healer.chatmode.md      # Test debugging agent
├── .vscode/
│   └── mcp.json            # MCP server configuration for Playwright
├── tests/                  # Directory for generated test files
│   └── example.spec.ts     # Example Playwright test
├── .gitignore             # Standard Playwright ignores
├── package.json           # Project dependencies and metadata
├── playwright.config.ts   # Playwright test runner configuration
└── seed.spec.ts          # Template/seed test file
```

## Technology Stack

### Core Dependencies
- **@playwright/test** (v1.56.1) - Browser automation and testing framework
- **@types/node** (v24.9.2) - TypeScript type definitions for Node.js

### MCP Integration
The project uses the Playwright MCP server for AI-assisted test automation:
```json
{
  "servers": {
    "playwright-test": {
      "type": "stdio",
      "command": "npx",
      "args": ["playwright", "run-test-mcp-server"]
    }
  }
}
```

## Playwright Configuration

### Test Execution Settings
- **Test Directory**: `./tests`
- **Parallel Execution**: Fully parallel (all tests run concurrently)
- **CI Behavior**:
  - Retries: 2 (0 locally)
  - Workers: 1 (unlimited locally)
  - Fail on `test.only`: Yes
- **Reporter**: HTML report (generated in `playwright-report/`)
- **Tracing**: Enabled on first retry only

### Browser Support
The project is configured to test against:
- **Chromium** (Desktop Chrome profile)
- **Firefox** (Desktop Firefox profile)
- **WebKit** (Desktop Safari profile)

Mobile viewports and branded browsers (Edge, Chrome) are available but commented out.

## Development Workflows

### 1. Test Planning Workflow (Planner Agent)

**When to Use**: When you need to explore a web application and create comprehensive test scenarios.

**Tools Available**:
- File operations: `createFile`, `createDirectory`, `fileSearch`, `textSearch`, `listDirectory`, `readFile`
- Browser interaction: All `browser_*` tools (click, type, navigate, snapshot, etc.)
- Setup: `planner_setup_page`

**Process**:
1. Invoke `planner_setup_page` to initialize the browser
2. Navigate and explore the target web application
3. Identify all interactive elements, forms, and user flows
4. Analyze primary user journeys and edge cases
5. Create detailed test scenarios with:
   - Clear titles and descriptions
   - Step-by-step instructions
   - Expected outcomes
   - Success/failure criteria
6. Save as markdown file in structured format (see example below)

**Output Format**:
```markdown
# [Application Name] - Comprehensive Test Plan

## Application Overview
[Brief description of the application and features]

## Test Scenarios

### 1. [Feature Area]
**Seed:** `tests/seed.spec.ts`

#### 1.1 [Scenario Name]
**Steps:**
1. [Detailed step]
2. [Detailed step]

**Expected Results:**
- [Expected outcome]
- [Expected outcome]
```

### 2. Test Generation Workflow (Generator Agent)

**When to Use**: When you have a test plan and need to create executable Playwright tests.

**Tools Available**:
- File operations: `fileSearch`, `textSearch`, `listDirectory`, `readFile`
- Browser interaction: All core `browser_*` tools
- Generator tools: `generator_setup_page`, `generator_read_log`, `generator_write_test`

**Process**:
1. Obtain the test plan with all steps and verification specifications
2. Run `generator_setup_page` to initialize the scenario
3. For each step in the scenario:
   - Use Playwright tools to execute the step manually
   - Use the step description as the intent for each tool call
4. Retrieve the generator log via `generator_read_log`
5. Immediately invoke `generator_write_test` with the generated source code

**Code Generation Rules**:
- Each file contains a single test
- File name must be filesystem-friendly scenario name
- Test must be placed in a `test.describe` block matching the top-level plan item
- Test title must match the scenario name
- Include comments with step text before each step execution
- Do not duplicate comments if a step requires multiple actions
- Always follow best practices from the generator log

**Generated Test Structure**:
```typescript
// spec: specs/plan.md
// seed: tests/seed.spec.ts

test.describe('Feature Area', () => {
  test('Scenario Name', async ({ page }) => {
    // 1. Step description
    await page.click(...);

    // 2. Next step description
    await page.type(...);

    // 3. Verification step
    await expect(page).toHaveTitle(...);
  });
});
```

### 3. Test Debugging Workflow (Healer Agent)

**When to Use**: When Playwright tests are failing and need systematic debugging and fixing.

**Tools Available**:
- File operations: `createFile`, `createDirectory`, `editFiles`, `fileSearch`, `textSearch`, `listDirectory`, `readFile`
- Browser debugging: `browser_console_messages`, `browser_evaluate`, `browser_generate_locator`, `browser_network_requests`, `browser_snapshot`
- Test execution: `test_debug`, `test_list`, `test_run`

**Process**:
1. **Initial Execution**: Run all tests using `test_run` to identify failures
2. **Debug Failed Tests**: For each failing test, run `test_debug`
3. **Error Investigation**: When the test pauses on errors:
   - Examine error details
   - Capture page snapshot for context
   - Analyze selectors, timing issues, or assertion failures
4. **Root Cause Analysis**: Determine underlying causes:
   - Changed element selectors
   - Timing/synchronization issues
   - Data dependencies or environment problems
   - Application changes breaking test assumptions
5. **Code Remediation**: Edit test code to fix issues:
   - Update selectors to match current application state
   - Fix assertions and expected values
   - Improve test reliability and maintainability
   - Use regex for dynamic data to create resilient locators
6. **Verification**: Restart the test after each fix
7. **Iteration**: Repeat until the test passes cleanly

**Key Principles**:
- Be systematic and thorough
- Fix one error at a time and retest
- Prefer robust, maintainable solutions over quick hacks
- Use Playwright best practices
- Document findings and reasoning
- If error persists with high confidence the test is correct, mark as `test.fixme()` with explanatory comment
- Never use `networkidle` or deprecated APIs
- Do not ask questions; do the most reasonable thing to pass the test

## Key Conventions for AI Assistants

### Code Style
- **Module System**: CommonJS (`"type": "commonjs"` in package.json)
- **File Naming**: Use kebab-case for test files (e.g., `add-valid-todo.spec.ts`)
- **Test Structure**: Always use `test.describe()` for grouping related tests
- **Comments**: Add step descriptions as comments before each action in generated tests

### Test Writing Best Practices
1. **Imports**: Always import from `@playwright/test`
   ```typescript
   import { test, expect } from '@playwright/test';
   ```

2. **Selectors**: Prefer role-based selectors for reliability
   ```typescript
   await page.getByRole('link', { name: 'Get started' }).click();
   ```

3. **Assertions**: Use Playwright's built-in assertions
   ```typescript
   await expect(page).toHaveTitle(/Playwright/);
   await expect(element).toBeVisible();
   ```

4. **Page Navigation**: Use `page.goto()` for navigation
   ```typescript
   await page.goto('https://example.com');
   ```

5. **Test Independence**: Each test should be independent and runnable in any order

6. **Avoid Deprecated APIs**: Never use `waitForNavigation()`, `waitForTimeout()`, or `waitForLoadState('networkidle')`

### File Organization
- Place all test files in the `tests/` directory
- Use descriptive names that match the scenario being tested
- Group related tests using `test.describe()` blocks
- Include spec and seed references as comments at the top of generated files

### Git Workflow
- **Current Branch**: `claude/claude-md-mio1b1ep5tos5o48-01Bj7eNt3sU6PznW9Q4D1KGf`
- **Always develop on the designated Claude branch**
- **Commit** with clear, descriptive messages
- **Push** using `git push -u origin <branch-name>` when complete
- **Branch naming**: Must start with `claude/` and end with matching session ID
- **Retry logic**: For network failures, retry up to 4 times with exponential backoff (2s, 4s, 8s, 16s)

### Ignored Files
The following are automatically ignored (from `.gitignore`):
- `node_modules/`
- `/test-results/`
- `/playwright-report/`
- `/blob-report/`
- `/playwright/.cache/`
- `/playwright/.auth/`

## Running Tests

### Installation
```bash
npm install
```

### Execute Tests
```bash
# Run all tests
npx playwright test

# Run specific test file
npx playwright test tests/example.spec.ts

# Run with UI mode
npx playwright test --ui

# Run in headed mode (see browser)
npx playwright test --headed

# Run specific browser
npx playwright test --project=chromium
npx playwright test --project=firefox
npx playwright test --project=webkit
```

### View Reports
```bash
# Open HTML report
npx playwright show-report
```

### Debug Tests
```bash
# Run in debug mode
npx playwright test --debug

# Run specific test in debug mode
npx playwright test tests/example.spec.ts --debug
```

## Common Tasks for AI Assistants

### Creating a New Test from Scratch
1. Use the **Planner agent** to explore the application and create a test plan
2. Use the **Generator agent** to convert the plan into executable tests
3. Run the tests to verify they work
4. If tests fail, use the **Healer agent** to debug and fix them

### Fixing a Failing Test
1. Use the **Healer agent** to systematically debug the failure
2. Let the agent investigate, fix, and verify the test
3. Review the changes and commit if satisfied

### Adding Tests to Existing Suite
1. Review existing test files to understand the structure
2. Either manually write new tests following conventions, or
3. Use the Generator agent to create tests from a plan
4. Ensure tests are independent and follow naming conventions

### Updating Tests After Application Changes
1. Run tests to identify failures
2. Use Healer agent to update selectors and assertions
3. Verify all tests pass
4. Commit the updates

## Example Test Files

### Basic Test (from example.spec.ts)
```typescript
import { test, expect } from '@playwright/test';

test('has title', async ({ page }) => {
  await page.goto('https://playwright.dev/');
  await expect(page).toHaveTitle(/Playwright/);
});

test('get started link', async ({ page }) => {
  await page.goto('https://playwright.dev/');
  await page.getByRole('link', { name: 'Get started' }).click();
  await expect(page.getByRole('heading', { name: 'Installation' })).toBeVisible();
});
```

### Seed Template (from seed.spec.ts)
```typescript
import { test, expect } from '@playwright/test';

test.describe('Test group', () => {
  test('seed', async ({ page }) => {
    // generate code here.
  });
});
```

## Important Notes for AI Development

1. **Always read files before editing**: Never propose changes to code you haven't read
2. **Use specialized agents**: Leverage Planner, Generator, and Healer agents for their specific purposes
3. **Test independently**: Each test should be self-contained and not depend on other tests
4. **Parallel execution**: Tests run in parallel, so avoid shared state
5. **Browser contexts**: Each test gets a fresh browser context automatically
6. **No manual setup/teardown**: Playwright handles browser lifecycle
7. **Selector resilience**: Use role-based and semantic selectors over CSS/XPath when possible
8. **Error handling**: Tests automatically retry on CI (2 retries)
9. **Tracing**: Automatically captured on first retry for debugging
10. **MCP Server**: The Playwright MCP server must be running for agent workflows

## Troubleshooting

### Common Issues

**Tests failing after application updates**:
- Use Healer agent to systematically update selectors and assertions

**Flaky tests**:
- Avoid hardcoded waits; use Playwright's auto-waiting
- Check for race conditions
- Use more resilient selectors

**Slow test execution**:
- Tests run in parallel by default
- Check for unnecessary navigation or waits
- Consider using test fixtures for common setup

**MCP server not responding**:
- Verify `mcp.json` configuration
- Check that `playwright run-test-mcp-server` is available
- Restart the MCP server if needed

## Additional Resources

- [Playwright Documentation](https://playwright.dev/)
- [Playwright Best Practices](https://playwright.dev/docs/best-practices)
- [Playwright API Reference](https://playwright.dev/docs/api/class-playwright)
- [Test Generator Guide](https://playwright.dev/docs/codegen)
- [Debugging Guide](https://playwright.dev/docs/debug)

---

**Last Updated**: 2025-12-02
**Claude Code Version**: Sonnet 4.5
