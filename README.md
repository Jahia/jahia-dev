# Jahia Dev

This repository holds configuration files for Jahia projects.

If you are looking to start a new Jahia project, follow our [getting started guide](https://academy.jahia.com/tutorials-get-started/front-end-developer/introduction).

A project uses these files by URL, at a tag of this repository. A tag never moves, so a project changes its formatting or its lint rules only when it changes the tag in its URL.

## Installing the tools with mise

[mise](https://mise.jdx.dev/) installs dprint, oxlint and the native palantir-java-format at the versions that the project pins, on each machine and in the CI. Add them to the `mise.toml` at the root of the project, then run `mise install`:

```toml
[tools]
dprint = "0.66"
oxlint = "1"

[tools."http:palantir-java-format"]
version = "2.103.0"
bin = "palantir-java-format"

[tools."http:palantir-java-format".platforms]
linux-arm64 = { url = "https://repo1.maven.org/maven2/com/palantir/javaformat/palantir-java-format-native/{{version}}/palantir-java-format-native-{{version}}-nativeImage-linux-glibc_aarch64.bin" }
linux-x64 = { url = "https://repo1.maven.org/maven2/com/palantir/javaformat/palantir-java-format-native/{{version}}/palantir-java-format-native-{{version}}-nativeImage-linux-glibc_x86-64.bin" }
macos-arm64 = { url = "https://repo1.maven.org/maven2/com/palantir/javaformat/palantir-java-format-native/{{version}}/palantir-java-format-native-{{version}}-nativeImage-macos_aarch64.bin" }
```

- A project with no Java leaves out `palantir-java-format`. Palantir publishes no native binary for macOS on Intel or for Windows.
- oxlint runs `oxlint.config.ts` with Node.js, so the project also pins `node`, at 24 or later.
- In GitHub Actions, [`jdx/mise-action`](https://github.com/jdx/mise-action) installs the same tools from the same file.

## Formatting with dprint

[`dprint.json`](dprint.json) formats JavaScript, TypeScript, CSS, SCSS, GraphQL and Java. A project formats the files that a change adds, and leaves its existing files as they are.

Add a `dprint.json` at the root of the project:

```json
{
  "extends": "https://raw.githubusercontent.com/Jahia/jahia-dev/<tag>/dprint.json@<sha256>"
}
```

- `<sha256>` is the sha256 of the shared file at that tag. Without it, dprint ignores the plugin that formats Java, and reports nothing. dprint prints the expected sha256 in a `Note:` line.
- Java needs the native [palantir-java-format](https://repo1.maven.org/maven2/com/palantir/javaformat/palantir-java-format-native/) on the `PATH`, under the name `palantir-java-format`, as [mise](#installing-the-tools-with-mise) installs it.

Check the files that a change adds:

```bash
git diff --name-only --diff-filter=A origin/main...HEAD | xargs dprint check --allow-no-files
```

## Linting with oxlint

[`oxlintrc.json`](oxlintrc.json) holds the shared lint rules. The `extends` of an oxlint JSON configuration takes no URL, so a project loads the shared file from an `oxlint.config.ts` at its root. oxlint runs a TypeScript configuration through Node.js, and finds no `oxlint.config.mjs` unless `--config` names it. The script downloads the file once and keeps it in the temporary folder, so oxlint works offline after the first run:

```ts
import {createHash} from 'node:crypto';
import {mkdir, readFile, writeFile} from 'node:fs/promises';
import {tmpdir} from 'node:os';
import {join} from 'node:path';

const url = 'https://raw.githubusercontent.com/Jahia/jahia-dev/<tag>/oxlintrc.json';
const dir = join(tmpdir(), 'jahia-dev');
const cache = join(dir, `${createHash('sha256').update(url).digest('hex')}.json`);

async function load() {
  try {
    return JSON.parse(await readFile(cache, 'utf8'));
  } catch {}
  const response = await fetch(url);
  if (!response.ok) throw new Error(`${url}: HTTP ${response.status}`);
  const text = await response.text();
  await mkdir(dir, {recursive: true});
  await writeFile(cache, text);
  return JSON.parse(text);
}

export default {
  extends: [await load()],
  rules: {},
};
```

A project adds its own rules, plugins and globals next to `extends`.

---

This repository was restarted from scratch in December 2026. You can browse the previous files at: [b44f468aa0](https://github.com/Jahia/jahia-dev/tree/b44f468aa04504b0e7315cc1a8ad1da70c170834)
