---
name: suckless
description: Apply suckless philosophy to software engineering. Use when writing, reviewing, or refactoring code in any language (C, Go, shell, JavaScript, Node.js, TypeScript). Enforces minimal dependencies, single-responsibility functions, no speculative abstraction, Unix composition, and simplicity-first architecture. Trigger on: "keep it simple", "no bloat", "minimal dependencies", "unix philosophy", "suckless", or when the user wants clean, small, maintainable code without unnecessary complexity.
---

# Suckless Engineering Skill

Software should do one thing and do it well. Complexity is a bug, not a feature. If in doubt, leave it out.

Every decision — naming, structure, dependency, abstraction — is a trade-off against simplicity. Default to the simpler side. Always.

## Simplicity

- Solve the actual problem. Not the generalized version of it.
- Write the dumbest code that works. Clever code is a liability.
- If you need a comment to explain what code does, rewrite the code.
- No speculative abstractions. No "we might need this later." You won't.
- Flat is better than nested. Linear is better than recursive when both work.
- Small functions over long ones. Small files over large ones. Small modules over monoliths.

## No Unnecessary Dependencies

- Every dependency is code you didn't write but must maintain, trust, and ship.
- Ask: can this be done in 10 lines of standard library code? If yes, do that.
- `npm install` is not a solution. Understand what you're pulling in.
- Prefer zero-dependency implementations for small, well-defined problems.
- When a dependency is truly warranted, pin it. Understand its transitive graph.
- No dependency for something the runtime already provides (lodash for `Array.prototype`, moment for `Intl`, etc.).

## Do One Thing Well (Unix Philosophy)

- Each function, module, and binary has one job. Name it after that job.
- Compose small programs rather than building large ones.
- Accept input, emit output, report errors explicitly — design for pipelines.
- Avoid global state. Pass what you need explicitly.
- Your output is someone else's input.

## Code Style

- Names are documentation. Choose them carefully.
- No abbreviations unless they are universal (`i`, `err`, `ctx`, `buf`).
- No dead code. Remove it. Git remembers.
- No commented-out code. Remove it. Git remembers.
- Error handling is not optional. Every error either propagates or is handled. Silent failures are bugs.

### JavaScript / Node.js Specifics

- Prefer `const`. Use `let` only when reassignment is required. Never `var`.
- Prefer plain functions over classes unless you have stateful objects with multiple methods.
- No callback hell. Prefer `async/await`. Keep promise chains short.
- Avoid framework magic when a function call suffices.
- Prefer native APIs: `fetch` over `axios`, `fs/promises` over `fs`, `URL` over string manipulation.
- Do not use a build tool if the project doesn't need one. Many don't.
- TypeScript: `strict: true`, no `any`, no suppressed errors.

## Architecture

- Monolith first. Split only when the split pays for itself.
- No microservices for a problem one process can solve cleanly.
- No ORM if raw SQL or a thin query builder is clear enough.
- Configuration via environment variables. No invented config file formats.
- Separate I/O from logic. Pure functions are testable; functions that hit the network or disk are not.
- Avoid frameworks that own your main loop. Prefer libraries you call over frameworks that call you.

## Performance

- Don't optimize before you measure.
- Measure before you cache. Cache only what you've proven is slow.
- Algorithmic improvements beat micro-optimizations. Fix the O(n²) first.
- Memory you don't allocate is memory you don't leak.

## Interfaces

- Design interfaces for the caller, not the implementer.
- Fewer parameters are better. If you need more than four, pass a struct/object.
- Boolean parameters are a design smell. Split into two functions.
- Return errors explicitly. Don't throw for expected conditions.
- Public surface area is a contract. Keep it minimal.

## Testing

- Test behavior, not implementation. Tests that break on refactors are noise.
- Unit test pure logic. Integration test I/O boundaries.
- A test that is hard to write signals a design problem — fix the design.
- No mocks where a real implementation is cheap.
- Fast tests run. Slow tests don't. Keep the suite fast.

## File Structure

```
project/
  src/        # source only — no build artifacts
  test/       # mirrors src/ structure
  README      # what it does, how to build, how to run — nothing else
  Makefile    # or package.json scripts — one entry point to build/test/run
```

- No `utils.js` / `helpers.js` / `common.js`. Name things after what they do.
- No deep nesting. Three levels max. Flatten aggressively.
- One concept per file.

## What Not to Do

| Avoid | Reason |
|---|---|
| Abstract base classes for one implementation | Premature generalization |
| Factory factories | You are not building a framework |
| 300-line functions | Decompose |
| `any` in TypeScript | You are lying to the compiler |
| `// TODO` older than one sprint | Fix it or delete it |
| Dependencies for single utility functions | Write the function |
| `console.log` left in production | Use structured logging or nothing |
| Ignoring errors with `_` or empty catch | Handle or propagate |
| Config in code | Use environment variables |
| Mutation of shared state | Explicit arguments and return values |

## The Suckless Test

Before committing, ask:

1. Is this the simplest solution to the actual problem?
2. Does each piece do exactly one thing?
3. Can I delete any of this?
4. Would a competent programmer understand this in 60 seconds without help?
5. Does this add a dependency that earns its place?

If any answer is no, revise before committing.

## Commit Messages

```
component: short imperative summary (≤72 chars)

Why this change was necessary, if not obvious from the summary.
No bullet points. No Markdown. Plain text.
```

## References

- https://suckless.org/philosophy/
- https://www.catb.org/esr/writings/taoup/
- https://harmful.cat-v.org/software/
