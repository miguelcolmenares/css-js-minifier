# Documentation (TSDoc)

Read this when you write or review TSDoc comments. The scoped guide [`tsdoc-standards.instructions.md`](../instructions/tsdoc-standards.instructions.md) is the full reference for TypeScript files.

All TypeScript doc comments follow the [TSDoc](https://tsdoc.org/) specification, enforced at lint time by `eslint-plugin-tsdoc` (`tsdoc/syntax: "error"`).

CI also runs the `TSDoc` job of [`master.yml`](../workflows/master.yml), the `miguelcolmenares/jsdoc-to-tsdoc` Action pinned by commit SHA. It fails when an export has no TSDoc comment, when a comment has a syntax error, or when a legacy JSDoc tag is left. It excludes `site/src/presentation/components/ui/**`, the generated shadcn components. Test files are not checked, because the Action skips them by default. To run it locally on Node 24: `npx --yes jsdoc-to-tsdoc@1.0.0 check --exclude "**/components/ui/**"`.

**Key rules:**

- No `{type}` annotations in `@param` or `@returns` — TypeScript provides the types.
- No redundant tags: `@function`, `@async`, `@interface`, `@enum`, `@module` are not used.
- File-level docs use `@packageDocumentation` (not `@fileoverview`).
- Extended descriptions go in `@remarks` blocks (separate from the summary).
- Side effects are documented under `@remarks`, not a custom `@sideEffects` tag.
- Custom block tags `@since`, `@version`, `@author` are defined in `tsdoc.json`.

**Canonical function comment:**

````typescript
/**
 * Brief summary (one sentence, no tag).
 *
 * @remarks
 * Extended description, implementation details, side effects.
 *
 * @param name - Description without type braces
 * @returns Description without type braces
 *
 * @throws When something goes wrong
 *
 * @example
 * ```typescript
 * const result = doSomething('input');
 * ```
 */
````

**File header (entry points only):**

```typescript
/**
 * @packageDocumentation
 * One-line module summary.
 *
 * Extended description of what this module provides.
 *
 * @author Miguel Colmenares
 * @version X.Y.Z
 * @since X.Y.Z
 */
```

See [`.github/instructions/tsdoc-standards.instructions.md`](../instructions/tsdoc-standards.instructions.md) for the full reference.

## Documentation Standards

- **Comprehensive TSDoc**: Every function has detailed documentation with examples
- **Type Safety**: Interfaces and types for all major data structures
- **Error Handling**: Documented side effects and error conditions
- **Usage Examples**: Practical code examples in documentation
