# Working with this reference

1. Read the target repository’s instructions, configuration, and current change before using a guide here. Its version pins, build and test commands, and review gates win. Never copy this file into another repository as active policy without Jeff’s approval.
2. **Must** means a firm rule within its stated scope. **Default** means a preference with room for a better project-specific choice. **Observed** describes existing behavior, not an instruction to reproduce it.
3. Open only the guide relevant to the task. Keep project-specific notes outside this reference. Broad refactors, dependency upgrades, new frameworks, or tighter CI rules are not bundled with unrelated fixes.
4. Verify through the path people use. Record what you actually ran, on which revision, and what remains untested. Local tests, hosted CI, preview and production are distinct.
5. Never copy secrets, private client records, or credentials into this reference. Link to an appropriate source instead of carrying sensitive material over.

## License default for new public code

**Default:** For new code in Jeff’s personal repositories that he intends to publish and can license outright, use [MIT + No Claude (MITNC-1.0)](https://github.com/the-shop/mitnc/blob/main/LICENSE). It is source-available, not open source under the OSI definition. This does not apply to private or otherwise unpublished work, and it never authorizes making a private repository public.

- For a new public repo, use the upstream license text, identify the actual copyright holder, and make the README and package metadata describe the same license. Do not label it plain MIT or OSI-approved.
- For an existing repo, check its license, contribution terms, ownership, and third-party notices before proposing a change. Do not add per-file restrictions to otherwise incompatible projects or bundle a license change into routine work. Leave the current terms in place until Jeff approves a repo-specific licensing change.
- Do not change upstream, client, collaborator, or vendored code without the relevant rights. A new license does not revoke permissions already granted for earlier versions.
