# Conventions

## Naming
- **Files**: `kebab-case.ts`
- **Components**: `PascalCase.tsx`
- **Functions**: `camelCase`
- **Constants**: `SCREAMING_SNAKE_CASE`
- **Types/Interfaces**: `PascalCase`

## Git
- Commits: conventional commits (`feat:`, `fix:`, `chore:`, etc.)
- Branches: `type/short-description` (e.g., `feat/user-auth`)
- PR titles match commit convention

## Code Organization
- One component per file
- Colocate tests: `Button.tsx` + `Button.test.tsx`
- Colocate styles if not using Tailwind
- Group by feature when app grows large

## TypeScript
- Strict mode always
- Prefer `interface` for objects, `type` for unions/primitives
- No `any` - use `unknown` and narrow
- Export types alongside their implementations

## Error Handling
- Use Result pattern or explicit error returns for expected failures
- Let unexpected errors bubble up
- User-facing errors get friendly messages

## Testing
- Test behavior, not implementation
- Focus on business logic and edge cases
- Don't test UI unless it has complex interactions
