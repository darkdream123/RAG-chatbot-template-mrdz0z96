```markdown
# RAG-chatbot-template-mrdz0z96 Development Patterns

> Auto-generated skill from repository analysis

## Overview
This skill teaches you the core development patterns and conventions used in the `RAG-chatbot-template-mrdz0z96` TypeScript repository. You'll learn how to structure files, write imports/exports, follow commit message patterns, and set up and run tests. This guide is ideal for contributors or maintainers aiming for consistency and best practices in this codebase.

## Coding Conventions

### File Naming
- Use **camelCase** for file names.
  - Example: `chatEngine.ts`, `userSessionManager.ts`

### Import Style
- Use **relative imports** for modules within the project.
  - Example:
    ```typescript
    import { getSession } from './sessionManager';
    ```

### Export Style
- Use **named exports** instead of default exports.
  - Example:
    ```typescript
    // In chatEngine.ts
    export function startChat() { ... }
    export const CHAT_TIMEOUT = 3000;
    ```

### Commit Messages
- Freeform commit messages, sometimes with prefixes.
- Average commit message length: ~64 characters.
  - Example:
    ```
    Add initial chatbot session management logic
    ```

## Workflows

### Adding a New Module
**Trigger:** When you need to add a new feature or utility.
**Command:** `/add-module`

1. Create a new file using camelCase (e.g., `featureHandler.ts`).
2. Write your logic using named exports.
3. Import dependencies using relative paths.
4. Add appropriate tests in a corresponding `*.test.ts` file.
5. Commit with a clear, descriptive message.

### Running Tests
**Trigger:** When you want to verify code correctness.
**Command:** `/run-tests`

1. Identify test files (pattern: `*.test.*`).
2. Use the project's test runner (framework unknown; check package scripts or documentation).
3. Run the test command (e.g., `npm test` or `yarn test`).
4. Review test output and fix any failures.

### Refactoring Code
**Trigger:** When improving or restructuring existing code.
**Command:** `/refactor`

1. Locate the module(s) to refactor.
2. Update code, maintaining camelCase file naming and relative imports.
3. Ensure all exports remain named.
4. Update or add tests as needed.
5. Commit changes with a descriptive message.

## Testing Patterns

- Test files follow the `*.test.*` pattern (e.g., `chatEngine.test.ts`).
- The testing framework is not specified; check `package.json` for details.
- Tests should cover new and existing features.
- Example test file:
  ```typescript
  // chatEngine.test.ts
  import { startChat } from './chatEngine';

  describe('startChat', () => {
    it('should initialize a new chat session', () => {
      // test logic here
    });
  });
  ```

## Commands
| Command      | Purpose                                   |
|--------------|-------------------------------------------|
| /add-module  | Scaffold and add a new module             |
| /run-tests   | Run all tests in the codebase             |
| /refactor    | Refactor code while following conventions |
```
