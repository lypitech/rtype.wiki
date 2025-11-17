# Cloning

```bash
git clone git@github.com:lypitech/rtype.git
```

# Build
This project uses **CMake** as its build system.

### Build & Run
```bash
# Configure and generate build files
cmake -B build

# Compile the project
cmake --build build

# Move the resulting binary to the project root
mv build/rtype .

# Run the program
./rtype
```
### Other target

You can use the following custom build targets.

| Target  | Description                                                    |
| ------- | -------------------------------------------------------------- |
| `re`    | Rebuilds the project from scratch.                             |
| `clean` | Cleans the project of compilation files                        |
| `debug` | Builds the project with debugging symbols and logging enabled. |

Usage example:

```sh
cmake --build build --target clean
cmake --build build --target debug
```