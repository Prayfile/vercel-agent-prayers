# Vercel agent prayers

Vercel agent skills packaged as pray fragments and skill folders.

Unofficial GitHub fork of [vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills), converted into [pray](https://github.com/kiskolabs/pray) packages. This repository is not affiliated with or endorsed by the upstream authors.

Upstream README declares MIT. Attribute Vercel when redistributing.

Standing rules render into `AGENTS.md`. Situational procedures render as skills under `.agents/skills/`.

## Install pray

```sh
cargo install pray-cli --locked
```

Use pray 1.33.0 or newer.

## Use from a git source

```prayfile
prayfile "1"

source "vercel", git: "https://github.com/Prayfile/vercel-agent-prayers.git", distribution: "prayers"

compose "AGENTS.md" do
  pray ".agents/project.md"
  pray "vercel/getting-started", "~> 0.1", export: "guidance"
  pray "vercel/overview", "~> 0.1", export: "guidance"
  pray "vercel/composition-patterns", "~> 0.1", export: "guidance"
  pray "vercel/deploy-to-vercel", "~> 0.1", export: "guidance"
  pray "vercel/react-best-practices", "~> 0.1", export: "guidance"
end

tree ".agents/skills" do
  pray "vercel/composition-patterns", "~> 0.1", export: "skill"
  pray "vercel/deploy-to-vercel", "~> 0.1", export: "skill"
  pray "vercel/react-best-practices", "~> 0.1", export: "skill"
  pray "vercel/react-native-skills", "~> 0.1", export: "skill"
  pray "vercel/react-view-transitions", "~> 0.1", export: "skill"
  pray "vercel/vercel-cli-with-tokens", "~> 0.1", export: "skill"
  pray "vercel/vercel-optimize", "~> 0.1", export: "skill"
  pray "vercel/web-design-guidelines", "~> 0.1", export: "skill"
  pray "vercel/writing-guidelines", "~> 0.1", export: "skill"
end
```

## Use from a path checkout

```prayfile
prayfile "1"

source "vercel", path: "../vercel-agent-prayers/prayers"

compose "AGENTS.md" do
  pray ".agents/project.md"
  pray "vercel/getting-started", "~> 0.1", export: "guidance"
  pray "vercel/overview", "~> 0.1", export: "guidance"
  pray "vercel/composition-patterns", "~> 0.1", export: "guidance"
  pray "vercel/deploy-to-vercel", "~> 0.1", export: "guidance"
  pray "vercel/react-best-practices", "~> 0.1", export: "guidance"
end

tree ".agents/skills" do
  pray "vercel/composition-patterns", "~> 0.1", export: "skill"
  pray "vercel/deploy-to-vercel", "~> 0.1", export: "skill"
  pray "vercel/react-best-practices", "~> 0.1", export: "skill"
  pray "vercel/react-native-skills", "~> 0.1", export: "skill"
  pray "vercel/react-view-transitions", "~> 0.1", export: "skill"
  pray "vercel/vercel-cli-with-tokens", "~> 0.1", export: "skill"
  pray "vercel/vercel-optimize", "~> 0.1", export: "skill"
  pray "vercel/web-design-guidelines", "~> 0.1", export: "skill"
  pray "vercel/writing-guidelines", "~> 0.1", export: "skill"
end
```

Then:

```sh
pray install
pray verify
```

## Package catalog

- `vercel/composition-patterns` - Vercel composition-patterns skill: Composition patterns for building flexible, maintainable React components. Avoid
- `vercel/deploy-to-vercel` - Vercel deploy-to-vercel skill: Deploy any project to Vercel. **Always deploy as preview** (not production) unless the user explicitly asks for producti
- `vercel/react-best-practices` - Vercel react-best-practices skill: Comprehensive performance optimization guide for React and Next.js applications, maintained by Vercel. Contains 70 rules
- `vercel/react-native-skills` - Vercel react-native-skills skill: Comprehensive best practices for React Native and Expo applications. Contains
- `vercel/react-view-transitions` - Vercel react-view-transitions skill: Animate between UI states using the browser's native `document.startViewTransition`. Declare *what* with `<ViewTransitio
- `vercel/vercel-cli-with-tokens` - Vercel vercel-cli-with-tokens skill: Deploy and manage projects on Vercel using the CLI with token-based authentication, without relying on `vercel login`.
- `vercel/vercel-optimize` - Vercel vercel-optimize skill: Run an observability-first Vercel optimization audit. Do not inspect source files until `signals.json` exists and a dete
- `vercel/web-design-guidelines` - Vercel web-design-guidelines skill: Review files for compliance with Web Interface Guidelines.
- `vercel/writing-guidelines` - Vercel writing-guidelines skill: Review files for compliance with Writing Guidelines.

## Develop this repository

```sh
pray install
pray verify
pray package
```

Source prayers live under `prayers/<name>/`. Git install reads the published `prayers/v1/` catalog.
