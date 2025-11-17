
## Code Style
- Use `kebab-case` for branch names.
- Follow the [Google C++ guidlines](https://google.github.io/styleguide/cppguide.html "https://google.github.io/styleguide/cppguide.html")

## VCS Workflow

1. Create a new branch starting from `main` before altering code.
2. Each branch must follow this format:
	- `feat/scope`
	- `fix/scope`
	- `ref/scope`
	- `hotfix/id`
3. Before updating `dev`:
	- **Rebase** `dev` -> *`current_branch`*
	- **Fix** potential conflicts
	- **Create Pull Request** *`current_branch`* -> `dev`
	> [!MANDATORY]
        > **Complete the checklists**.
	- **Rebase** the pull request
4. Before merging into `main`:
	- **Rebase** `main` -> `dev`
	- **Fix** potential conflicts
	- **Create Pull Request** *`dev`* -> `main`
	- > [!MANDATORY]
> **Complete the checklists**.
	- **Rebase** the pull request
5. Use this form of [git karma](https://karma-runner.github.io/6.4/dev/git-commit-msg.html):
	> [!IMPORTANT]
	> Use a preterit action verb for the description 
	- *Feature*: `feat(scope): description`
	- *Fix*: `fix(scope): description`
	- *Refactor*: `ref(scope): description`
	- *Fixing coding style*: `style(scope): description`
	- **Example:**  `feat(server>protocol): Added new packet type`
6. Specify whole scope in the commit message (ex: `server>ecs>player`)
7. For `main`, **PR** must be reviewed by at least 1 member
8. **Releases** must be validated by all members
9. Create **Releases**

