# Contributing Guidelines

Thank you for considering contributing to this project! By participating, you agree to follow these guidelines to ensure a smooth and collaborative development process.

## Table of Contents
- [Code Style](#code-style)
- [Commit Message Conventions](#commit-message-conventions)
- [Branch Naming](#branch-naming)
- [Pull Request Process](#pull-request-process)
- [Reporting Issues](#reporting-issues)
- [License](#license)

## Code Style
- Follow the existing code style of the project. Use the same indentation, naming conventions, and formatting.
- For Python, adhere to **PEP 8**. Use tools like `black` and `flake8` to format and lint your code.
- For JavaScript/TypeScript, follow **StandardJS** or the project's ESLint configuration.
- Write clear, concise comments where necessary, and keep documentation up‑to‑date.

## Commit Message Conventions
- Use the **Conventional Commits** specification:
  - `feat:` for new features
  - `fix:` for bug fixes
  - `docs:` for documentation changes
  - `style:` for code style changes (no functional impact)
  - `refactor:` for code restructuring without behavior change
  - `test:` for adding or updating tests
  - `chore:` for maintenance tasks
- Commit messages should be written in the imperative mood, e.g., `Add support for XYZ`.
- Include a short summary (≤50 characters) followed by an optional body describing the change in more detail.

## Branch Naming
- Use descriptive, kebab‑case branch names.
- Prefixes:
  - `feature/` for new features (e.g., `feature/add-login`)
  - `bugfix/` for bug fixes (e.g., `bugfix/fix-crash-on-startup`)
  - `hotfix/` for urgent production fixes (e.g., `hotfix/critical-security-patch`)
  - `docs/` for documentation updates (e.g., `docs/update-readme`)
- Keep branches focused on a single purpose; avoid mixing unrelated changes.

## Pull Request Process
1. **Fork** the repository and create a new branch following the naming convention.
2. Ensure your code passes all existing tests and linting checks.
3. Write clear commit messages as described above.
4. Push your branch to your fork and open a **Pull Request** (PR) against the `main` branch.
5. In the PR description, include:
   - A brief summary of the changes.
   - Related issue numbers (e.g., `closes #42`).
   - Any additional context or screenshots if applicable.
6. Request review from at least one maintainer.
7. Address feedback, push additional commits, and **re‑base** if necessary to keep a linear history.
8. Once approved, the maintainer will merge the PR using **squash and merge** to keep a clean commit history.

## Reporting Issues
- Use the GitHub **Issues** tab to report bugs or suggest enhancements.
- Provide a clear title, description, steps to reproduce (for bugs), and any relevant logs or screenshots.
- Search existing issues before opening a new one to avoid duplicates.

## License
By contributing, you agree that your contributions will be licensed under the project's existing license.

---

We appreciate your contributions and look forward to collaborating with you!
