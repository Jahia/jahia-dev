# Jahia Dev

This repository holds configuration files for Jahia projects.

If you are looking to start a new Jahia project, follow our [getting started guide](https://academy.jahia.com/tutorials-get-started/front-end-developer/introduction).

A project uses these files by URL, at a tag of this repository. A tag never moves, so a project changes its formatting or its lint rules only when it changes the tag in its URL.

## Installing the tools with mise

[mise](https://mise.jdx.dev/) installs the tools at the versions that the project pins, on each machine and in the CI. Add them to the `mise.toml` at the root of the project, then run `mise install`:

```toml
[tools]
node = "24"
dprint = "0.67"
"npm:oxlint" = "1"

[tools."http:palantir-java-format"]
version = "2.103.0"
bin = "palantir-java-format"

[tools."http:palantir-java-format".platforms]
linux-arm64 = { url = "https://repo1.maven.org/maven2/com/palantir/javaformat/palantir-java-format-native/{{version}}/palantir-java-format-native-{{version}}-nativeImage-linux-glibc_aarch64.bin" }
linux-x64 = { url = "https://repo1.maven.org/maven2/com/palantir/javaformat/palantir-java-format-native/{{version}}/palantir-java-format-native-{{version}}-nativeImage-linux-glibc_x86-64.bin" }
macos-arm64 = { url = "https://repo1.maven.org/maven2/com/palantir/javaformat/palantir-java-format-native/{{version}}/palantir-java-format-native-{{version}}-nativeImage-macos_aarch64.bin" }
```

- A project with no Java leaves out `palantir-java-format`. Palantir publishes no native binary for macOS on Intel or for Windows.
- oxlint comes from npm: its standalone binary cannot read `oxlint.config.ts`.
- In GitHub Actions, [`jdx/mise-action`](https://github.com/jdx/mise-action) installs the same tools from the same file.

## Formatting with dprint

[`dprint.json`](dprint.json) formats JavaScript, TypeScript, CSS, SCSS, GraphQL and Java. Add a `dprint.json` at the root of the project:

```json
{
  "extends": "https://raw.githubusercontent.com/Jahia/jahia-dev/<tag>/dprint.json@<sha256>"
}
```

- `<sha256>` is the sha256 of the shared file at that tag. Without it, dprint silently skips the Java plugin. dprint prints the expected sha256 in a `Note:` line.
- Java needs the native `palantir-java-format` on the `PATH`, as [mise](#installing-the-tools-with-mise) installs it.

A project formats only the files that a change adds or modifies. With no file, `dprint check` checks the whole project.

## Linting with oxlint

[`oxlintrc.json`](oxlintrc.json) holds the shared lint rules. oxlint cannot `extends` a URL, so a project loads it from an `oxlint.config.ts` at its root, which caches it and works offline after the first run:

```ts
import {createHash} from 'node:crypto';
import {mkdir, readFile, writeFile} from 'node:fs/promises';

const url = 'https://raw.githubusercontent.com/Jahia/jahia-dev/<tag>/oxlintrc.json';
const sha256 = '<sha256>';
const cache = new URL(`node_modules/.cache/jahia-dev/${sha256}.json`, import.meta.url);
const digest = (text: string) => createHash('sha256').update(text).digest('hex');

async function load() {
  const cached = await readFile(cache, 'utf8').catch(() => '');
  if (digest(cached) === sha256) return JSON.parse(cached);
  const response = await fetch(url);
  if (!response.ok) throw new Error(`${url}: HTTP ${response.status}`);
  const text = await response.text();
  if (digest(text) !== sha256) throw new Error(`${url}: sha256 is ${digest(text)}`);
  await mkdir(new URL('.', cache), {recursive: true});
  await writeFile(cache, text);
  return JSON.parse(text);
}

const shared = await load();

export default {
  extends: [shared],
  env: shared.env,
  globals: shared.globals,
  rules: {},
};
```

- `<sha256>` is the sha256 of the shared file at that tag. On a mismatch, the script prints the real one.
- oxlint ignores the `env` and `globals` of an extended file, so the script copies them. A project adds its own as in `globals: {...shared.globals, myGlobal: 'readonly'}`.
- A project that runs `tsc` adds `oxlint.config.ts` to `exclude` in its `tsconfig.json`.

---

This repository was restarted from scratch in December 2026. You can browse the previous files at: [b44f468aa0](https://github.com/Jahia/jahia-dev/tree/b44f468aa04504b0e7315cc1a8ad1da70c170834)
