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

source "vercel", git: "https://github.com/Prayfile/vercel-agent-prayers.git", path: "prayers"

compose "AGENTS.md" do
  pray ".agents/project.md"
  pray "prayfile/getting-started", "~> 0.1", export: "guidance"
  pray "prayfile/overview", "~> 0.1", export: "guidance"
  pray "prayfile/composition-patterns", "~> 0.1", export: "guidance"
  pray "prayfile/deploy-to-vercel", "~> 0.1", export: "guidance"
  pray "prayfile/react-best-practices", "~> 0.1", export: "guidance"
end

tree ".agents/skills" do
  pray "prayfile/composition-patterns", "~> 0.1", export: "skill"
  pray "prayfile/deploy-to-vercel", "~> 0.1", export: "skill"
  pray "prayfile/react-best-practices", "~> 0.1", export: "skill"
  pray "prayfile/react-native-skills", "~> 0.1", export: "skill"
  pray "prayfile/react-view-transitions", "~> 0.1", export: "skill"
  pray "prayfile/vercel-cli-with-tokens", "~> 0.1", export: "skill"
  pray "prayfile/vercel-optimize", "~> 0.1", export: "skill"
  pray "prayfile/web-design-guidelines", "~> 0.1", export: "skill"
  pray "prayfile/writing-guidelines", "~> 0.1", export: "skill"
end
```

## Use from a path checkout

```prayfile
prayfile "1"

compose "AGENTS.md" do
  pray ".agents/project.md"
  pray "prayfile/getting-started", path: "../vercel-agent-prayers/prayers/getting-started", export: "guidance"
  pray "prayfile/overview", path: "../vercel-agent-prayers/prayers/overview", export: "guidance"
  pray "prayfile/composition-patterns", path: "../vercel-agent-prayers/prayers/composition-patterns", export: "guidance"
  pray "prayfile/deploy-to-vercel", path: "../vercel-agent-prayers/prayers/deploy-to-vercel", export: "guidance"
  pray "prayfile/react-best-practices", path: "../vercel-agent-prayers/prayers/react-best-practices", export: "guidance"
end

tree ".agents/skills" do
  pray "prayfile/composition-patterns", path: "../vercel-agent-prayers/prayers/composition-patterns", export: "skill"
  pray "prayfile/deploy-to-vercel", path: "../vercel-agent-prayers/prayers/deploy-to-vercel", export: "skill"
  pray "prayfile/react-best-practices", path: "../vercel-agent-prayers/prayers/react-best-practices", export: "skill"
  pray "prayfile/react-native-skills", path: "../vercel-agent-prayers/prayers/react-native-skills", export: "skill"
  pray "prayfile/react-view-transitions", path: "../vercel-agent-prayers/prayers/react-view-transitions", export: "skill"
  pray "prayfile/vercel-cli-with-tokens", path: "../vercel-agent-prayers/prayers/vercel-cli-with-tokens", export: "skill"
  pray "prayfile/vercel-optimize", path: "../vercel-agent-prayers/prayers/vercel-optimize", export: "skill"
  pray "prayfile/web-design-guidelines", path: "../vercel-agent-prayers/prayers/web-design-guidelines", export: "skill"
  pray "prayfile/writing-guidelines", path: "../vercel-agent-prayers/prayers/writing-guidelines", export: "skill"
end
```

Then:

```sh
pray install
pray verify
```

## Package catalog

- `prayfile/composition-patterns` - Vercel composition-patterns skill packaged for pray
- `prayfile/deploy-to-vercel` - Vercel deploy-to-vercel skill packaged for pray
- `prayfile/react-best-practices` - Vercel react-best-practices skill packaged for pray
- `prayfile/react-native-skills` - Vercel react-native-skills skill packaged for pray
- `prayfile/react-view-transitions` - Vercel react-view-transitions skill packaged for pray
- `prayfile/vercel-cli-with-tokens` - Vercel vercel-cli-with-tokens skill packaged for pray
- `prayfile/vercel-optimize` - Vercel vercel-optimize skill packaged for pray
- `prayfile/web-design-guidelines` - Vercel web-design-guidelines skill packaged for pray
- `prayfile/writing-guidelines` - Vercel writing-guidelines skill packaged for pray

## Develop this repository

```sh
pray install
pray verify
pray package
```

Source prayers live under `prayers/<name>/`. Git install reads that path source. This repository does not publish a `prayers/v1/` catalog yet.
