# Contributing

Each repository has its own `CONTRIBUTING.md` with its setup, checks and rules; read that first. Where a repository has none, this applies:

1. Branch from `dev`: `feat/<thing>`, `fix/<thing>`, `chore/<thing>` or `docs/<thing>`.
2. Open a pull request against `dev` (from your fork if you have read access). Describe what changed, why, and how you tested it, with screenshots for anything visual. A pull request aimed at `main` is moved to `dev` automatically, and branch names without one of the prefixes above fail the flow check.
3. Checks must pass and one person must approve. Squash-merge. Merging into `dev` deploys preview; the platform team promotes `dev` to `main`, and production deploys only once that release is approved.
4. Commits follow [Conventional Commits](https://www.conventionalcommits.org/) (`feat(home): add the app tour`). No line crediting an AI tool (`Co-Authored-By: Claude`, `Claude-Session:`, "Generated with ..."): CI refuses them.
5. No em dashes in copy, comments, docs or commits.

Need a change in a repository you cannot see (an API endpoint, a shared package, a new image)? Open an issue with the **Platform request** form.

Security problems: see [SECURITY.md](./SECURITY.md), never an issue.
