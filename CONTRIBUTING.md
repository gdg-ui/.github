<div align="center">

# Contributing to GDG on Campus Universitas Indonesia 
🔵🔴🟡🟢

</div>

Thank you for your interest in contributing! GDG on Campus UI is a student community built around one idea: **Learn. Build. Share.** Every contribution, big or small, helps the community grow.
 
> This guide applies to all repositories in the [gdg-ui](https://github.com/gdg-ui) organization unless a repository has its own `CONTRIBUTING.md`.
 
## Code of Conduct
 
By participating, you agree to follow our [Code of Conduct](CODE_OF_CONDUCT.md). Please be respectful and welcoming to everyone.
 
## Ways to contribute
 
- **Report a bug** or **suggest an improvement** by opening an issue.
- **Contribute code** to our community projects.
- **Improve learning materials** by fixing typos, clarifying explanations, adding examples or exercises to our Study Jam materials.
- **Improve documentation**, including READMEs and guides.
- **Share feedback** on sessions, materials, and projects.
If you are new to open source, look for issues labeled `good first issue`.
 
## Before you start
 
1. Search existing [issues](../../issues) and pull requests to avoid duplicates.
2. For anything bigger than a small fix, open an issue first and describe what you plan to do. This avoids wasted effort if the change does not fit the project.
3. Wait for a maintainer to confirm, or comment that you want to work on it so we can assign it to you.
## Development workflow
 
### For External contributors (forks)
 
1. Fork the repository.
2. Clone your fork and create a branch from `main`:
```bash
git checkout -b <type>/<short-description>
```
3. Make your changes, then commit (see [Commit messages](#commit-messages)).
4. Push your branch and open a pull request against `main`.

### For GDGoC UI core team members
 
Create a branch directly in the repository (no fork needed) from the latest `main`. Never push directly to `main`: it is protected and changes go through pull requests. 
If you do not have membership to our Organization, please contact the current Director of Curriculum.
 
### Branch naming
 
Use `<type>/<short-description>` in lowercase with hyphens:
 
| Type | Use for |
| --- | --- |
| `feat` | A new feature or new material |
| `fix` | A bug fix or a correction |
| `docs` | Documentation-only changes |
| `style` | Formatting or design changes with no logic change |
| `refactor` | Code restructuring without changing behavior |
| `chore` | Tooling, dependencies, or configuration |
 
Examples: `feat/study-jam-3-exercises`, `fix/navbar-mobile-overflow`, `docs/update-readme`.
 
## Commit messages
 
We follow [Conventional Commits](https://www.conventionalcommits.org/):
 
```
<type>(optional scope): <short summary in imperative mood>
```
 
Examples:
 
```
feat(website): add events page
fix(ds-materials): correct pandas example in session 2
docs: update contribution guide
```
 
Keep the summary under about 72 characters and write it in English.
 
## Pull requests

- Make sure the project builds and any existing checks pass before requesting review.
- Do not include secrets, credentials, or personal data in any commit.

### Review process
 
1. At least one maintainer reviews every pull request.
2. Address review comments by pushing new commits to the same branch.
3. A maintainer merges the pull request once it is approved and checks pass.
 
## Questions
 
- Ask in the community Discord: TBA
- Or open a discussion or issue in the relevant repository.

Thank you for helping make GDG on Campus UI better! 🔵🔴🟡🟢
