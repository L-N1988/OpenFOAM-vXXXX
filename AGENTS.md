# Repository Guidelines

## Project Structure & Module Organization
`src/` contains the core OpenFOAM libraries; most components include local `Make/files`, `Make/options`, and sometimes `Allwmake`. `applications/` holds end-user binaries, split across `solvers/`, `utilities/`, `tools/`, and `test/`. `tutorials/` contains runnable validation cases, usually with `Allrun` and `Allclean` scripts. `wmake/` is the build toolchain, `etc/` defines the runtime/build environment, and `modules/` plus `plugins/` contain optional extensions. `META-INFO/` stores release and build metadata.

## Build, Test, and Development Commands
Run `source etc/bashrc` before building so `WM_PROJECT_DIR`, compiler, MPI, and paths are set correctly.

`./Allwmake -j` builds the full repository.

`(cd src && ./Allwmake)` rebuilds libraries only.

`(cd applications && ./Allwmake)` rebuilds solvers and utilities.

`wmake` or `wmake libso` in a component directory builds a single target from its `Make/` files.

`wclean` removes local objects before a clean rebuild.

`(cd tutorials && ./Alltest -init)` prepares tutorial tests; run without `-init` to execute them.

`(cd applications/test/00-dummy && ./Allwmake)` is a minimal toolchain sanity check.

## Coding Style & Naming Conventions
Follow the surrounding OpenFOAM C++ style exactly: 4-space indentation, opening braces on the next line, namespace-qualified definitions, and concise comments only where clarification is needed. Keep filenames aligned with types, typically `ClassName.H`, `ClassName.C`, and `ClassNameTemplates.C`. New libraries and executables must be registered in `Make/files`; include paths and linked libraries belong in `Make/options`. No repo-wide formatter is enforced here, so consistency with nearby code is the rule.

## Testing Guidelines
Prefer targeted validation close to the change. For solver or library work, compile the affected directory and run at least one relevant `tutorials/.../Allrun` case or a focused `tutorials/Alltest` invocation. For infrastructure or container changes, add or extend an `applications/test/` case. No fixed coverage threshold is defined in-tree; include the exact commands you used in the change description.

## Commit & Pull Request Guidelines
Recent commits use uppercase prefixes such as `COMP:`, `DOC:`, `CONFIG:`, `RELEASE:`, and `SUBMODULE:` followed by a short summary. Keep commits focused on one subsystem. Pull requests should state the impact, list touched areas, link the related issue when available, and include build/test evidence. Screenshots are only useful for documentation or presentation changes, which are uncommon in this repository.
