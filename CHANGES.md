# Changelog

**1.6.2** (2026-12-02)

* **Breaking:** every tox environment installs its Django version together with the package's `dependencies`, so the
  dependencies fit that Django version, and runs `uv pip check` before the tests. A package whose environment is
  inconsistent, e.g. because a dependency of its newest release does not support an older Django version in the
  matrix, used to run its tests anyway and now fails in `commands_pre`
* Added `additional_test_combinations`: `TestCombination(python=[...], django=[...], packages={...})` entries add
  tox environments such as `django52-djangocms50` and CI jobs that pin package versions on top of the Python × Django
  matrix. `render-templates` stops if a combination uses a Python or Django version the package does not support,
  pairs versions Django does not support or lists a package version that is not a release version such as `5.0`
* The rendered CI lists its test jobs explicitly instead of as a Python × Django product with exclusions. Job names
  stay the same for the Python × Django jobs. The uv cache key and the coverage artifacts are named after the tox
  environment, so matrix jobs that share a Python version no longer race to save the same cache
* Added `has_docs` (default `True`). With `has_docs=False`, `render-templates` skips `docs/` and
  `.readthedocs.yaml`, built-in and local templates alike, and leaves files rendered earlier in place. The rendered
  README drops the documentation badge, the documentation link and the Read the Docs release steps,
  `CONTRIBUTING.md` drops the documentation section, and `pyproject.toml` links the README and `CHANGES.md` on
  GitHub as documentation and changelog. `READTHEDOCS_PYTHON_VERSIONS` is only checked when `has_docs` is set
* Added `test_settings_module` (default `"settings"`), the Django settings module that tox, `run-tests` and the
  rendered `CONTRIBUTING.md` pass to pytest via `--ds`
* Rendered packages declare their licence as a PEP 639 SPDX expression with `license-files` instead of the licence
  classifier. `LICENSE_GPL` renders as `GPL-3.0-or-later`. The build requires `hatchling>=1.27`. package-foundry
  itself declares its licence the same way
* `render-templates` stops with a hint for an unknown `license`
* The translation section in the rendered `CONTRIBUTING.md` is a section of its own instead of a subsection of the
  documentation section
* Added a test suite, which CI runs next to pre-commit on Python 3.13, 3.14 and 3.15
* `run-tests` no longer adds the optional dependencies to the `dependencies` of the loaded metadata

* `render-templates` works on a new package that has only `.package-foundry/metadata.py`. The module's `__init__.py`
  is no longer required for rendering and is created afterwards
* `render-templates` no longer adds a second `__version__ = "1.0.0"` to an `__init__.py` whose version uses single
  quotes or isn't `MAJOR.MINOR.PATCH`, which made the package build as version 1.0.0
* `render-templates` reads and writes `__init__.py` as UTF-8, so a `claim` with non-ASCII characters no longer breaks
  the import of the package on Windows, and backslashes in the `claim` are written as they are
* `ruff_ignore_list` and `ruff_file_based_ignore_list` default to empty lists, so a `metadata.py` without them
  renders. `optional_dependencies` defaults to an empty dict, and `render-templates` stops with a hint if it has no
  `dev` extra, which the rendered CI, tox and Read the Docs setup install
* The README walks through setting up a new package step by step, including the module's `__init__.py`, tests,
  documentation, Read the Docs, executable scripts and editable installs, and describes the release steps of a
  package

**1.6.1** (2026-11-18)
  * Switched the maintenance tooling from ambient-package-update to package-foundry; its configuration now lives in
    `.package-foundry/`
  * Updated the development dependencies to Sphinx 9 (`sphinx~=9.0`) and typer 0.29; package-foundry is only installed
    on Python 3.13 and newer
  * Updated the ruff pre-commit hook to v0.17.5 and `astral-sh/setup-uv` to v10.3.3
  * The documentation badge in the README is served by shields.io, and the Sphinx copyright names Beyonder GmbH

**1.6.0** (2026-11-12)
  * Added support for Python 3.15 (with Django 6.1)

**1.5.1** (2026-10-21)
  * Updated the linting and CI setup to the current ambient-package-update template (ruff 0.17.1, `actions/checkout` v7, `actions/setup-python` v7)
  * Fixed the Sphinx configuration for sphinx-rtd-theme 3, removing the documentation build warnings
  * Fixed broken links in the pre-commit section of `CONTRIBUTING.md`
  * Stopped committing `uv.lock`, since the package is a library and the lockfile never reaches its users

**1.5.0** (2026-08-27)
  * Added support for Django 6.1
  * **Breaking change:** Dropped support for Django 4.2, whose extended support ended in April 2026
  * Updated the linting and CI setup to the current ambient-package-update template

**1.4.0** (2026-07-09)
  * Added `SIGNED_COOKIE_LEGACY_SALT_FALLBACK` to the settings removed in Django 7.0 (#18)

**1.3.1** (2026-07-03)
  * Updated company and maintainer information to "Beyonder Deutschland"

**1.3.0** (2026-07-03)
  * **Breaking change:** Dropped support for Python 3.10 (nearing end-of-life in October 2026)
  * Added support for Python 3.14
  * Added native uv support to the rendered Read the Docs configuration
  * Replaced the unmaintained "m2r2" documentation dependency with "sphinx-mdinclude"
  * Added a Code of Conduct, issue templates and a pull request template to rendered packages
  * Made the single-version CI and Read the Docs jobs track the newest supported Python version
  * Bumped rendered single-version jobs to Python 3.14
  * Added a cache suffix to the uv setup step to avoid CI cache namespace conflicts
  * Excluded unsupported Python/Django combinations (Python 3.14 with Django 4.2 and 5.2) from the rendered CI matrix
  * Fixed the rendered ruff target-version to track the minimum supported Python (matching requires-python) instead of the newest
  * Removed the stale .md source suffix from the rendered Sphinx config, since sphinx-mdinclude provides only the mdinclude directive (not a Markdown source parser)

**1.2.1** (2026-05-27)
  * Fixed incorrect removal versions for several settings: `DATABASE_*` / `TEST_DATABASE_*` (1.2 → 1.4),
    `TRANSACTIONS_MANAGED` (1.4 → 1.8), `AUTH_PROFILE_MODULE` (1.5 → 1.7), the legacy `TEST_*` database
    settings (1.7 → 1.8) and `PASSWORD_RESET_TIMEOUT_DAYS` (3.0 → 4.0)
  * Fixed version comparison so double-digit minor versions (e.g. Django 1.10) are evaluated correctly

**1.2.0** (2026-05-27)
  * Added known settings deprecations from Django 6.1: the `EMAIL_*` settings (replaced by `MAILERS`) and `USE_BLANK_CHOICE_DASH`

**1.1.8** (2026-03-30)
  * Maintenance updates via ambient-package-update

**1.1.7** (2026-03-30)
  * Maintenance updates via ambient-package-update

**1.1.6** (2025-12-16)
  * Added official deprecation docs to readme

**1.1.5** (2025-12-11)
  * Maintenance updates via ambient-package-update

**1.1.4** (2025-10-15)
  * Maintenance updates via ambient-package-update

**1.1.3** (2025-10-10)
  * Maintenance updates via ambient-package-update

**1.1.2** (2025-10-09)
  * Maintenance updates via ambient-package-update

**1.1.1** (2025-10-09)
  * Maintenance updates via ambient-package-update

**1.1.0** (2025-10-08)
  * Added known deprecations for `FORMS_URLFIELD_ASSUME_HTTPS` and `URLIZE_ASSUME_HTTPS`

**1.0.9** (2025-06-05)
  * Fixed issue of wrong deprecation version for `SECURE_BROWSER_XSS_FILTER`

**1.0.8** (2025-05-29)
  * Maintenance updates via ambient-package-update

**1.0.7** (2025-04-03)
  * Maintenance updates via ambient-package-update

**1.0.6** (2025-02-15)
  * Maintenance updates via ambient-package-update

**1.0.5** (2024-11-28)
   * Fixed display bug with two-digit Django versions

**1.0.4** (2024-11-20)
   * Improved docs

**1.0.3** (2024-11-19)
   * Added screenshot to documentation for clarification

**1.0.2** (2024-11-19)
   * Moved `DEFAULT_FILE_STORAGE` removal from Django 3.1 to Django 5.1

**1.0.1** (2024-11-19)
   * Added docs at RTD

**1.0.0** (2024-11-19)
   * Added system checks for all known setting variable removals since Django v1.0
