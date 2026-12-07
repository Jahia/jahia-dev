# Jahia Dev

This repository holds configuration files for Jahia projects.

If you are looking to start a new Jahia project, follow our [getting started guide](https://academy.jahia.com/tutorials-get-started/front-end-developer/introduction).

A project uses these files by URL, at a tag of this repository. A tag never moves, so a project changes its formatting or its lint rules only when it changes the tag in its URL.

## Installing the tools with mise

[mise](https://mise.jdx.dev/) installs Node.js, dprint, oxlint and the native palantir-java-format at the versions that the project pins, on each machine and in the CI. Add them to the `mise.toml` at the root of the project, then run `mise install`:

```toml
[tools]
node = "24"
dprint = "0.66"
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
- `npm:oxlint` installs the npm package of oxlint, which runs `oxlint.config.ts` with Node.js 24 or later. With `oxlint = "1"`, mise installs a standalone binary, which has no JavaScript runtime and stops on `oxlint.config.ts`.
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
git merge-base origin/main HEAD > /dev/null &&
  git diff --relative --name-only --diff-filter=A -z origin/main...HEAD |
  xargs -0 -r dprint check --allow-no-files
```

- `git merge-base` stops the check if `origin/main` is missing, or if the local history has no commit that is in both `origin/main` and `HEAD`. In the second case, `git merge-base` exits with status 1 and prints no message. A shallow clone can lack `origin/main` or that commit, so in GitHub Actions, set `fetch-depth: 0` on `actions/checkout`.
- Without `git merge-base`, a failed `git diff` passes the check, because a pipeline exits with the status of its last command.
- `--relative` gives the paths from the current folder, as dprint reads them. Without it, a project below the root of its git repository passes the check with no file checked.
- `xargs -r` runs nothing when the change adds no file. Without `-r`, GNU `xargs` on Linux runs `dprint check` once with no file, and dprint then checks the whole project. The `xargs` of macOS runs nothing on an empty list, with or without `-r`.
- `-z` and `-0` give dprint a file name with a space or a non-ASCII character unchanged.
- For a change based on a branch other than `main`, replace each `origin/main` with `origin/<branch>`.

## Linting with oxlint

[`oxlintrc.json`](oxlintrc.json) holds the shared lint rules. The `extends` of an oxlint JSON configuration takes no URL, so a project loads the shared file from an `oxlint.config.ts` at its root. oxlint runs a TypeScript configuration through Node.js, and finds no `oxlint.config.mjs` unless `--config` names it. The script downloads the file once, checks its sha256, and keeps it in `node_modules/.cache/jahia-dev`, so oxlint works offline after the first run:

```ts
import {createHash} from 'node:crypto';
import {mkdir, readFile, writeFile} from 'node:fs/promises';

const url = 'https://raw.githubusercontent.com/Jahia/jahia-dev/<tag>/oxlintrc.json';
const sha256 = '<sha256>';
const dir = new URL('node_modules/.cache/jahia-dev/', import.meta.url);
const cache = new URL(`${sha256}.json`, dir);

function digest(text: string) {
  return createHash('sha256').update(text).digest('hex');
}

async function download() {
  const response = await fetch(url);
  if (!response.ok) throw new Error(`HTTP ${response.status}`);
  return response.text();
}

async function load() {
  const cached = await readFile(cache, 'utf8').catch((error) => {
    if (error.code !== 'ENOENT') throw error;
  });
  if (typeof cached === 'string' && digest(cached) === sha256) return JSON.parse(cached);
  const text = await download().catch((error) => {
    throw new Error(`${url}: ${error.cause?.code ?? error.message}`, {cause: error});
  });
  if (digest(text) !== sha256) throw new Error(`${url}: sha256 is ${digest(text)}, not ${sha256}`);
  await mkdir(dir, {recursive: true});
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

- `<sha256>` is the sha256 of the shared file at that tag. With another value, the script stops and prints the sha256 of the file that it downloaded.
- The script reads the cached file if its sha256 is correct. It downloads the file again if the cached file is missing or has another sha256, and it stops on any other read error.
- oxlint 1.96.0 applies the plugins, the categories and the rules of a file that `extends` names, but not its `env` and its `globals`. The script therefore copies `env` and `globals` from the shared file.
- A project that runs `tsc` adds `oxlint.config.ts` to the `exclude` of its `tsconfig.json`, because the script runs in Node.js and not in the browser.

A project adds its own rules and plugins next to `extends`. It adds its own globals to the shared ones, as in `globals: {...shared.globals, myGlobal: 'readonly'}`, and does the same for `env`.

---

This repository was restarted from scratch in December 2026. You can browse the previous files at: [b44f468aa0](https://github.com/Jahia/jahia-dev/tree/b44f468aa04504b0e7315cc1a8ad1da70c170834)
