# Cloning

```bash
git clone --recurse-submodules git@github.com:lypitech/rtype.git
cd rtype
```

### Config your git
*This makes your git trigger our `pre-commit` hook*
```sh
git config core.hooksPath .githooks
```

# Build

---
### Preamble
This project uses **CMake** as its build system.
Make sure to have it installed.
This project uses [`conan`](https://conan.io/downloads) as its build system.
You can read how to setup `conan` in [docs/setup_conan.md](/docs/setup_conan.md).

> [!NOTE]
> On certain Linux environment (Red Hat), you may need additional dependencies for building.
> If conan returns an error, run this command:
> ```sh
> sudo dnf install -y \
>     libxcb-devel libfontenc-devel libXaw-devel libXcomposite-devel \
>     libXdmcp-devel libXtst-devel libxkbfile-devel libXres-devel \
>     libXScrnSaver-devel xcb-util-wm-devel xcb-util-image-devel \
>     xcb-util-keysyms-devel xcb-util-renderutil-devel libXdamage-devel \
>     libXxf86vm-devel libXv-devel xcb-util-devel libuuid-devel \
>     xcb-util-cursor-devel
> ```

---

### Build & Run

Setup the **conan** environment:

```sh
conan install . --output-folder=build/ --build=missing -s compiler.cppstd=23
```


```sh
# Configure and generate build files
# To compile unit tests for a specific library, add `-D<LIB_NAME>_BUILD_TESTS=ON`
#   Libraries names are RTNT (Network), RTECS (ECS) and RTENG (Game Engine)
#   For example: `cmake -B build -DRTNT_BUILD_TESTS=ON -DRTECS_BUILD_TESTS=ON` will generate build files for both Network and ECS library.
cmake -B build            # For Makefile
cmake -B build -G Ninja   # For Ninja

cmake -B build -D<LIB_NAME>_BUILD_TESTS=ON 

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