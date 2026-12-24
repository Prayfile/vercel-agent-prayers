## react view transitions

- Keep packaged skill scripts inert unless the operator runs them;
- Use the `react-view-transitions` skill when the task matches: Animate between UI states using the browser's native `document.startViewTransition`. Declare *what* with `<ViewTransition>`, trigger *when* with `startTransition` / `useDeferredValue` / `Suspense`, control *how* with CSS classes. Unsupported browsers skip animations gracefully;

Related: procedures, examples, and source rationale live in the `react-view-transitions` skill.
