# React and Next.js

**Default:** keep feature code together and state close to what uses it. Derive values from existing props or state instead of storing a second copy. Start with the project’s existing components and styling system, not a new library.

- Use effects to synchronize with something outside React; calculate derived values during render and do event-driven work in the event handler.
- In Next.js App Router, follow the existing server/client boundary and data-loading conventions. Add a client boundary where browser APIs or interaction need it. Don’t transplant React Router into an app that already has routing.
- Make loading, empty, error and success paths distinguishable. Verify keyboard focus after navigation, overlays and menu actions.
- Authentication belongs to the project’s established design. Don’t add a browser-storage token pattern from a general guide.
- Naming, default versus named exports, and CSS modules versus Tailwind are repository decisions, not universal rules.

Reference: [React: You Might Not Need an Effect](https://react.dev/learn/you-might-not-need-an-effect).
