# ts-ianf-strict-template

A copier template that makes a project on the TypeScript preset, `~/projects/typescript/presets/ts-preset-ianf-strict-2`. See README.md.

## Being phased out

This template is being phased out, with ts-ianf-strict-baseline and ts-ianf-strict-shared-code: don't add features to it. New projects are to start from the preset instead, and the template goes once they can. ts-result-object was made from it (its `.copier-answers.yml`), so `copier update` stops working there when it goes. Its own tasks are still the old layout, with no `pre-commit` task, so run `devbox run -- task check` before finishing a change; it stays outside the agent worktree pool. Its sample test compares with `toEqual`, against the rules, because `assertEqual` is only in the unpublished ts-ianf-strict-shared-code.
