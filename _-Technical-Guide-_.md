This project is structured as polyglot monorepo. It uses [Justfile](https://github.com/casey/just) to define the common task which runs all language-specific tasks and [watchexec](https://github.com/watchexec/watchexec) to run a task on file change. For tasks that are specific to some programming language, it will use their own. For example:

| Language | CLI | Config File |
|--|--|--|
| Javascript | `npm` or `lerna` | package.json + lerna.json |
| Rust | `cargo` | Cargo.toml |
| Python | `pipenv` | Pipfile |