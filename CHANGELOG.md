# Changelog

All notable changes to this project will be documented in this file.

## Release 0.2.1

**Bugfixes**

- Compare the virtual environment's Python version with the requested interpreter's
  `-VV` output to detect version changes, replacing the symlink target check.
- Resolve Python version requests through `uv run --no-project -p` when checking
  whether the virtual environment needs to be recreated.

## Release 0.2.0

**Features**

- Recreate virtual environments when the requested Python interpreter changes.
- Clear and recreate virtual environments when requirements change, then reinstall
  packages and record the installed packages in a `.pipfreeze` file.

**Changes**

- Move managed requirements files out of virtual environments into
  `${uv::install::prefix}/requirements/<name>/` (under `/opt/uv` by default), so
  they survive virtual environment recreation.

## Release 0.1.1

**Bugfixes**

- Replace `Stdlib::Compat::Array` with Puppet's built-in `Array` type when
  processing pip environment variables.

**Changes**

- Add the MIT license file.

## Release 0.1.0

**Features**

- Add `uv::install` to install uv from its release archive with a configurable
  version and installation prefix.
- Add `uv::venv` to create seeded virtual environments using a Python version or
  an absolute interpreter path, with optional access to system site packages.
- Install packages from inline requirements or a local requirements file, with
  configurable pip environment variables and support for `PIP_CONFIG_FILE`.
- Include `/usr/bin` in the package installation path.
