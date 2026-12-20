# JavaScript and TypeScript

**Default:** use TypeScript for new application code when it fits; preserve an existing JavaScript or other stack unless the task calls for a change. Keep the project’s module, formatting, and package-manager conventions.

**Must:** check where the code actually runs. Browser, Node, Bun and Cloudflare Workers are different environments. Read package engines, lockfile, CI and deployment config. For example, a type definition for `Object.groupBy` does not prove the deployed runtime implements it. Use a supported built-in when it keeps the code simpler; otherwise choose a small fallback or explain why a dependency is needed.

- Use arrays for ordered lists, Sets for membership and uniqueness, and Maps for key-to-value lookup. Pick the simplest structure that matches the job.
- Validate data at the boundary (forms, APIs, files). A TypeScript assertion is not validation.
- Use sequential awaits for dependent steps. Keep parallel calls bounded when the input can grow; cancel stale work where supported.
- Preserve the error cause when adding context. Don’t turn a failed request into an empty success state.
- Test the normal path and an edge case that could actually break. Don’t claim a runtime works because its types compiled.

Reference: [MDN Baseline](https://developer.mozilla.org/en-US/docs/Glossary/Baseline/Compatibility).
