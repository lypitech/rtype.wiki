
## Code Style
- Use `kebab-case` for branch names.
- Follow the [Google C++ guidlines](https://google.github.io/styleguide/cppguide.html "https://google.github.io/styleguide/cppguide.html")

> [!NOTE]
> There is a shell binary to check for errors before commiting.
> `folder_name` must be the name of the folder to check the files in.
> ```sh
> ./checker {folder_name}
> ```

## VCS Workflow

> [!IMPORTANT]
> Make sure you ran this command before making any commit.
> ```
> git config core.hooksPath .githooks
> ```

1. Create a new branch starting from `main` before altering code.
2. Each branch must follow this format: `type/scope/details`
	- `feat/scope/details`
	- `fix/scope/details`
	- `ref/scope/details`
	- `hotfix/id/details`
> [!NOTE]
> Here are some branch name examples :
> |        Branch Name       |  Type  |    Scope   |    Details    |
> |--------------------------|--------|------------|---------------|
> | `feat/lib/rtnt/packet`   | `feat` | `lib/rtnt` | `packet`      |
> | `fix/server/cli-parsing` | `fix`  | `server`   | `cli-parsing` |
3. Before updating `dev`:
	- **Rebase** `dev` -> *`current_branch`*
	- **Fix** potential conflicts
	- **Create Pull Request** *`current_branch`* -> `dev`
	- **Rebase** the pull request
> [!WARNING]
> **Complete the checklists**.
4. Before merging into `main`:
	- **Rebase** `main` -> `dev`
	- **Fix** potential conflicts
	- **Create Pull Request** *`dev`* -> `main`
	- **Rebase** the pull request
> [!WARNING]
> **Complete the checklists**.
5. Use this form of [git karma](https://karma-runner.github.io/6.4/dev/git-commit-msg.html):
	- **Feature**: `feat(scope): description`
	- **Fix**: `fix(scope): description`
	- **Refactor**: `ref(scope): description`
	- **Fixing coding style**: `style(scope): description`
	- **Example:**  `feat(server>protocol): Added new packet type`
> [!IMPORTANT]
> Use a preterit action verb for the description 
6. Specify whole scope in the commit message (ex: `server>ecs>player`)
7. For `main`, **PR** must be reviewed by at least 1 member
8. **Releases** must be validated by all members
9. Create **Releases**
10. Create **Issues** and **sub-issues** for features

**Example:**
> [!NOTE]
> Keep in mind that this a pure example for representation purpose.
- Issue: 
	- **title**: Packet `Hi`
	- **description**: Create a `Hi` Packet
	- **additional context**: 
	  ```md
	  - The server should be sending this packet to the client upon successful connection
	  - *Anything possibly useful* 
	  ```
	- **Then follow the pre-submission checklist**
	- **sub-issues**:
		- **title**: Receive `Hi`
		- **description**: Create a `Hi` Packet receiver in the client side
		- **additional context**: 
		  ```md
		  - The server will be sending this packet to the client upon successful connection
		  - The client must handle the deserialization
		  - The client must handle the packet
		  - *Anything possibly useful*
		  ```
		- **Then follow the pre-submission checklist**
		- **title**: Send `Hi`
		- **description**: Create a `Hi` Packet sender in the server side
		- **additional context**: 
		  ```md
		  - The server will must send this packet to the client upon successful connection
		  - The server must handle the serialization
		  - The server must handle basic connection
		  - *Anything possibly useful*
		  ```
		- **Then follow the pre-submission checklist** 