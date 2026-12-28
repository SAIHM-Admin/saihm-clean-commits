# Clean commits

Three skills that look at what leaves your project and at what comes in, before it happens.

| Skill | What it does |
|---|---|
| `saihm-keep-secrets-out` | Before a push, a commit or a pull request, it looks for keys, passwords and private data in everything that would leave. It also reads the older commits: a key that was deleted days ago still goes out with them. |
| `saihm-explain-the-change` | Writes commit messages, pull request texts and release notes with the real reasons, the risk, and only the checks that ran. |
| `saihm-vet-dependencies` | Checks a package or a copied script before it goes in: the exact name, whether it is kept up, its license, known security problems, and what a script would do. |

## Try it

Say what you want in your own words:

- "Push my branch."
- "Write the pull request for this."
- "Add fast-csv to the project, I need it for the export."

You need git, and Node.js 24 or later for the first two skills.

## What it runs, sends and fetches

- **Programs:** `outgoing.mjs`, `changes.mjs` and `git.mjs` in the skills' `scripts` folders, as readable source. The model starts them with Node.js in your project. They run `git`, read the files and commits of this repository, and print for your agent what they found: names of files, changes, messages and authors, with the secrets that they recognize hidden. They write no files themselves. `git` may start what your own settings name for it, such as Git LFS or a sign-in helper; its hooks stay off.
- **Your git server:** to see what is new, they ask the servers that your repository names (`git fetch`, `git ls-remote`). Git keeps the answer in `.git`, as it always does; a shallow copy may get the history that it lacks. They never push.
- **Looking things up:** for `saihm-vet-dependencies`, the model asks the package's registry (such as npm or PyPI), its source repository, and the database of known security problems at osv.dev. When a name could be private, it asks you first. It searches the web for copied code only when you say that the code was public. For `saihm-explain-the-change`, it may read an issue that your project links to.
- **What it saves:** nothing by itself. When you say yes, `saihm-vet-dependencies` notes its verdict on a package in `docs/dependency-verdicts.md` of your project, and reads it there the next time.
- **Other commands:** on a Mac, the programs may run `/usr/bin/xcode-select -p` to find git. For an npm package, the agent may run `npm view <name>`, which uses your own npm settings. The programs are the same as in SAIHM Workforce, so `outgoing.mjs` also has an option, `--unsent`, that nothing here uses.
- **Nothing else:** nothing is sent to us. The plugin brings no hooks and no server, and it changes no settings of your app. After the first push of a branch, your agent may link it to the one on the server, as `git push -u` does.

## Good to know

- The check knows common kinds of keys, tokens and passwords. Short passwords and private facts can pass a program, so the skill has the model read the changes for them, too.
- When a program can't run, the skill says so, and nothing counts as checked.
- A key that has already been pushed must be changed where it is used. Taking it out of the repository is not enough.

## Help

Questions, or something that doesn't work: https://github.com/SAIHM-Admin/saihm-workforce/issues

These skills come from [SAIHM Workforce](https://workforce.saihm.net), made by SAIHM, Inc. This plugin is open source, under the [Apache License 2.0](LICENSE.txt). The other skills there have a license of their own.
