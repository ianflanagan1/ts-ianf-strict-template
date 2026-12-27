# ts-ianf-strict-template

A [copier](https://copier.readthedocs.io) template for a Node TypeScript project that starts on `@ianflanagan1/ts-preset-ianf-strict-2` and passes its own `devbox run -- task check` from the first commit.

```sh
copier copy --trust gh:ianflanagan1/ts-ianf-strict-template my-project
```

`--trust` lets copier run the template's one task, `pnpm install` inside the new project's devbox, which writes the lockfile that `devbox run -- task setup` installs from.

## What a project gets

- devbox, through the preset's `plugin.json`, pinning Node, pnpm, go-task and coupled
- a `Taskfile.yml` whose `fix`, `fix:check`, `lint`, `analyze`, `test:unit`, `test:all`, `pre-commit` and `check` run the preset's tasks of the same names, and a git pre-commit hook, `.githooks/pre-commit`, that runs `pre-commit`; `task setup` turns it on
- `tsconfig.json`, `eslint.config.js` and `.prettierrc.json` as the preset's stubs, which only point at its settings; its `lint` fails on any change to them, and on settings of the project's own
- the tools the preset runs (tsc, ESLint, Prettier, dependency-cruiser, knip, vitest) as `devDependencies`, at exactly the versions the preset names
- a `Result` type, a `main()` top-level handler, a GitHub Actions workflow that runs `devbox run -- task check`
- a `.gitignore` with `/cache/`, where the preset's tasks keep Prettier's, tsc's and ESLint's caches
- `.config/agent-worktrees.toml`, so parallel Claude Code sessions can each work in a slot of the agent worktree pool
- a `CLAUDE.md` to fill in
- `.config/ianf-repo-tools.toml` with the integration mode you choose (`direct`, `pr-rebase` or `pr-merge`), which [repo-list and repo-fix](https://github.com/ianflanagan1/repo-tools) read; there's no default

Settings that belong to every project live in the preset, so they reach existing projects when it changes. The template only holds what can't be a package: devbox's include, the Taskfile's few lines, the hook, CI and starting files.

Until the preset is on npm, a project links its checkout by absolute path (the `preset_version` question's default), and CI can't install it.

## Keeping a project current

```sh
copier update --trust
```

merges what changed in the template since the project was made (it reads `.copier-answers.yml`), leaving conflicts to resolve as with a git merge.

## Development

```sh
devbox run -- task check   # generate a project and run its check
```

`devbox run -- task check PRESET=link:/path/to/a/checkout` tries another checkout of the preset.
