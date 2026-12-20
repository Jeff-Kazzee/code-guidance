# Astro and Svelte

**Default:** keep document-like pages as HTML by default. Add client code for an interaction that needs it. In a Svelte 5 project, follow the project’s Svelte and component-library conventions; use existing primitives before inventing controls.

- Use real links and buttons. Test Enter, Tab and Shift+Tab, visible focus, and a narrow layout. If an animation changes how a state is reached, also test with it off.
- For motion, respect the system preference on first paint. If the site has a manual control, keep it discoverable and persistent without losing navigation or focus. A smaller-looking control can still have a generous hit area.
- Keep forms wired to their intended backend. Preview and production bindings are separate. Never submit a live inquiry just to prove navigation works.
- Check the built output, not just the dev server. Reports and tests have different jobs; don’t turn an informational report into a blocking gate without a separate decision.
