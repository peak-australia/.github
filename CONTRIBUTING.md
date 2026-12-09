<div align="center">

<img alt="Contributing to Peak" src="https://raw.githubusercontent.com/peak-australia/.github/main/assets/readme-banner-repo.webp" width="100%">

<p>
<a href="./SECURITY.md"><img alt="Security" src="https://img.shields.io/badge/Security-000000?style=for-the-badge&labelColor=000000&logo=letsencrypt&logoColor=white"></a>
</p>

</div>

Each repository has its own `CONTRIBUTING.md` with its setup, checks and rules; read that first. Where a repository has none, this applies:

<details>
<summary>Diagram source</summary>

```diagram
flow "How work flows" direction=down desc="Work happens on a feat branch, which opens a pull request into dev. The PR flow check moves any pull request aimed at main back to dev, and the checks must pass before one approval and a squash merge. Merging into dev deploys the preview site. The platform team promotes dev to main in its own pull request, and the release gate deploys production only when every check passed and an approver signed off."

node feat step "feat/* branch" sub="in your fork or the repo" icon=lucide:git-branch
node checks service "PR flow and checks" sub="Verify, standards, no AI co-authors" icon=lucide:list-checks
node dev step "dev" sub="one approval, squash merge" icon=lucide:git-merge
node preview client "Preview site" sub="check your change here"
node main step "main" sub="platform team promotes" icon=lucide:git-merge
node gate decision "Release gate" sub="green and approved?"
node live client "Production"

feat -> checks : "opens PR into dev"
checks -> dev : "merge"
dev ..> preview : "deploys to"
dev -> main : "promote"
main -> gate : "triggers"
gate -> live : "yes: deploys to"
```

</details>

<!-- diagram:start id="how-work-flows" hash="aab68ecc67cd" -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/diagrams/how-work-flows.dark.svg">
  <img alt="How work flows: 7 nodes, 6 connections. Work happens on a feat branch, which opens a pull request into dev. The PR flow check moves any pull request aimed at main back to dev, and the checks must pass before one approval and a squash merge. Merging into dev deploys the preview site. The platform team promotes dev to main in its own pull request, and the release gate deploys production only when every check passed and an approver signed off." src="https://raw.githubusercontent.com/peak-australia/.github/main/assets/diagrams/how-work-flows.svg">
</picture>

<details>
<summary>Text description</summary>

**Nodes:**

- feat/* branch (in your fork or the repo), step
- PR flow and checks (Verify, standards, no AI co-authors), service
- dev (one approval, squash merge), step
- Preview site (check your change here), client
- main (platform team promotes), step
- Release gate (green and approved?), decision
- Production, client

**Connections:**

- feat/* branch to PR flow and checks: opens PR into dev
- PR flow and checks to dev: merge
- dev to Preview site (dotted): deploys to
- dev to main: promote
- main to Release gate: triggers
- Release gate to Production: yes: deploys to

</details>
<!-- diagram:end -->

1. Branch from `dev`: `feat/<thing>`, `fix/<thing>`, `chore/<thing>` or `docs/<thing>`.
2. Open a pull request against `dev` (from your fork if you have read access). Describe what changed, why, and how you tested it, with screenshots for anything visual. A pull request aimed at `main` is moved to `dev` automatically, and branch names without one of the prefixes above fail the flow check.
3. Checks must pass and one person must approve. Squash-merge. Merging into `dev` deploys preview; the platform team promotes `dev` to `main`, and production deploys only once that release is approved.
4. Commits follow [Conventional Commits](https://www.conventionalcommits.org/) (`feat(home): add the app tour`). No line crediting an AI tool (`Co-Authored-By: Claude`, `Claude-Session:`, "Generated with ..."): CI refuses them.
5. No em dashes in copy, comments, docs or commits.

Need a change in a repository you cannot see (an API endpoint, a shared package, a new image)? Open an issue with the **Platform request** form.

Security problems: see [SECURITY.md](./SECURITY.md), never an issue.

---

<div align="center">

<br>

<a href="https://buungroup.com"><img alt="Designed, built and run by Buun Group. © Peak Physique Pty Ltd, ABN 48 695 910 779" src="https://raw.githubusercontent.com/peak-australia/.github/main/assets/readme-footer.webp" width="100%"></a>

</div>
