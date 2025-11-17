
## Code Style
- Use kebab-case for branch names.
- Follow the [Google Cpp guidlines](https://google.github.io/styleguide/cppguide.html "https://google.github.io/styleguide/cppguide.html")

## VCS Workflow

1. Create a new branch starting from main before altering code.
2. Each branch must follow this format:
	-  feat/scope
	- fix/scode
	- ref/scope
	- hotfix/id
3. Before updating dev:
	- **Rebase** `dev` -> *`current_branch`*
	- **Fix** potential conflicts
	- **Create Pull Request** *`current_branch`* -> `dev`
	- **Rebase** the pull request
4. Before merging into main:
	- **Rebase** `main` -> `dev`
	- **Fix** potential conflicts
	- **Create Pull Request** *`dev`* -> `main`
	- **Rebase** the pull request
5. Use this form of [git karma](https://karma-runner.github.io/6.4/dev/git-commit-msg.html):
	- *Feature*: `feat(scope): {Preterit verb} description`
	- *Fix*: `fix(scope): {Preterit verb} description`
	- *Refactor*: `ref(scope): {Preterit verb} description`
	- *Fixing coding style*: `style(scope): {Preterit verb} description`
	- **Example:**  `feat(server>protocol): Added new packet type`
6. Specify whole scope in the commit message (ex: `server>ecs>player`)
7. For `main`, **PR** must be reviewed by at least 1 member
8. **Releases** must be validated by the 4 member
9. Create **Releases**
