<h1>Release Notes</h1>

## Recent Changes

### Internal
- ⬆️ Update pymdown-extensions requirement from <13.0,>=10.0 to >=10.0,<14.0 ([#75](https://github.com/mindoffwork/django-mindoff/pull/75))
- ⬆️ Update pyarrow requirement from <26.0.0,>=17.0.0 to >=17.0.0,<27.0.0 ([#73](https://github.com/mindoffwork/django-mindoff/pull/73))

## v0.9.1

### Fixes
- 🐛 Load ROOT_URLCONF at queue worker boot instead of first task ([#71](https://github.com/mindoffwork/django-mindoff/pull/71))
- 🐛 Align auto_now literals with the staged column dtype ([#70](https://github.com/mindoffwork/django-mindoff/pull/70))

### Internal
- ⬆️ Update pymdown-extensions requirement from <12.0,>=10.0 to >=10.0,<13.0 ([#72](https://github.com/mindoffwork/django-mindoff/pull/72))

## v0.9.0

### Internal
- ⬆️ Bump actions/setup-python from 6 to 7 ([#58](https://github.com/mindoffwork/django-mindoff/pull/58))
- ⬆️ Update pyarrow requirement from <25.0.0,>=17.0.0 to >=17.0.0,<26.0.0 ([#54](https://github.com/mindoffwork/django-mindoff/pull/54))

### Fixes
- 🐛 Authenticate queue task endpoints with the originating API scheme ([#69](https://github.com/mindoffwork/django-mindoff/pull/69))
- 🐛 Classify unresolved foreign keys per row instead of raising ([#68](https://github.com/mindoffwork/django-mindoff/pull/68))
- 🐛 Dispose evicted CRUD engines outside the cache lock ([#64](https://github.com/mindoffwork/django-mindoff/pull/64))
- 🐛 Chunk foreign-key existence checks under the backend parameter ([#63](https://github.com/mindoffwork/django-mindoff/pull/63))
- 🐛 Fix Update batch-size limit for missing-column back-fill ([#62](https://github.com/mindoffwork/django-mindoff/pull/62))
- 🐛 Fix unbounded `atexit` growth in lazy read temp-file cleanup ([#61](https://github.com/mindoffwork/django-mindoff/pull/61))
- 🐛 Fix DjangoAppCreator startapp subprocess to use sys.executable ([#59](https://github.com/mindoffwork/django-mindoff/pull/59))

### Features
- 🌟 Add multi-database CRUD support ([#60](https://github.com/mindoffwork/django-mindoff/pull/60))

### Enhancements
- 🌟 Add is_validate_only dry-run flag to CRUD create/update ([#67](https://github.com/mindoffwork/django-mindoff/pull/67))
- ⚡ Optimize update behavior and memory management for CRUD writes ([#66](https://github.com/mindoffwork/django-mindoff/pull/66))
- 🌟 Write only caller-supplied columns on update ([#65](https://github.com/mindoffwork/django-mindoff/pull/65))

## v0.8.0

### Documentation
- 📝 Document CRUD benchmark results in README ([#37](https://github.com/mindoffwork/django-mindoff/pull/37))

### Internal
- ⬆️ Update pymdown-extensions requirement from <11.0,>=10.0 to >=10.0,<12.0 ([#49](https://github.com/mindoffwork/django-mindoff/pull/49))
- ⬆️ Update dramatiq requirement from <2.0,>=1.17.0 to >=1.17.0,<3.0 ([#48](https://github.com/mindoffwork/django-mindoff/pull/48))
- ⬆️ Update pyarrow requirement from <20.0.0,>=17.0.0 to >=17.0.0,<25.0.0 ([#46](https://github.com/mindoffwork/django-mindoff/pull/46))
- ⬆️ Bump actions/checkout from 6 to 7 ([#47](https://github.com/mindoffwork/django-mindoff/pull/47))
- ⬆️ Update pytest requirement from <9.0,>=8.0 to >=8.0,<10.0 ([#45](https://github.com/mindoffwork/django-mindoff/pull/45))
- ⬆️ Update redis requirement from <6.0.0,>=5.0.0 to >=5.0.0,<9.0.0 ([#44](https://github.com/mindoffwork/django-mindoff/pull/44))
- ⬆️ Update pandas requirement from <3.0,>=2.2.0 to >=2.2.0,<4.0 ([#43](https://github.com/mindoffwork/django-mindoff/pull/43))
- ⬆️ Bump actions/upload-artifact from 4 to 7 ([#42](https://github.com/mindoffwork/django-mindoff/pull/42))
- ⬆️ Bump actions/github-script from 7 to 9 ([#41](https://github.com/mindoffwork/django-mindoff/pull/41))
- ⬆️ Bump actions/setup-python from 5 to 6 ([#40](https://github.com/mindoffwork/django-mindoff/pull/40))
- ⬆️ Bump codecov/codecov-action from 4 to 7 ([#39](https://github.com/mindoffwork/django-mindoff/pull/39))
- 🔧 Add GitHub issue, PR, and Dependabot templates ([#38](https://github.com/mindoffwork/django-mindoff/pull/38))

### Fixes
- 🐛 Fix MOQueue get_user foreign-key resolution ([#52](https://github.com/mindoffwork/django-mindoff/pull/52))

## v0.7.0

### Enhancements
- 🔧 Update scaffold gitignore defaults ([#35](https://github.com/mindoffwork/django-mindoff/pull/35))
- ⚡ Optimize framework performance and simplify CRUD operations ([#34](https://github.com/mindoffwork/django-mindoff/pull/34))

### Documentation
- 📝 Refresh package messaging for Polars and queueing ([#36](https://github.com/mindoffwork/django-mindoff/pull/36))

## v0.6.0

### Enhancements
- ✨ Improve runtime safety and response resource guards ([#33](https://github.com/mindoffwork/django-mindoff/pull/33))
- ✨ Expand public API surface and harden compatibility coverage ([#32](https://github.com/mindoffwork/django-mindoff/pull/32))
- 💄 Refresh docs design and update README ([#31](https://github.com/mindoffwork/django-mindoff/pull/31))

## v0.5.0

### Enhancements
- 📝 Move documentation to package folder ([#27](https://github.com/mindoffwork/django-mindoff/pull/27))

### Features
- ✨ Add CORS defaults to init scaffold ([#28](https://github.com/mindoffwork/django-mindoff/pull/28))

### Fixes
- 🐛 Load parent models from all apps during foreign key selection ([#29](https://github.com/mindoffwork/django-mindoff/pull/29))

## v0.4.0

### Fixes

- 🐛 Fix exception code not matching response code ([#23](https://github.com/mindoffwork/django-mindoff/pull/23))

### Enhancements

- 🚚 Add top-level dramatiq worker entrypoint and remove legacy `_api_kit` worker module ([#26](https://github.com/mindoffwork/django-mindoff/pull/26))
- 🔨 Add AGENTS.md on `init` and corresponding tests ([#24](https://github.com/mindoffwork/django-mindoff/pull/24))

### Internal

- ♻️ Sanitize docstrings in the whole codebase ([#25](https://github.com/mindoffwork/django-mindoff/pull/25))

## v0.3.0

### Internal

- 👷 Update codecov status in root ci ([#19](https://github.com/mindoffwork/django-mindoff/pull/19))

### Documentation

- 📝 Update overall documentation and improve documentation design ([#20](https://github.com/mindoffwork/django-mindoff/pull/20))

### Fixes

- 🐛 Fix `init` to read the packages from metadata as fallback ([#21](https://github.com/mindoffwork/django-mindoff/pull/21))

### Enhancements

- ✨ Simplify default API class and Test Class template ([#22](https://github.com/mindoffwork/django-mindoff/pull/22))

## v0.2.0

### Features

- ✨ Add API queue mode implementation with full test coverage
- ✨ Add queue-mode support in TDD kit

### Fixes

- 🐛 Fix CRUD kit and API test regressions

### Enhancements

- ⚡ Optimize test cases across kits for broader coverage
- ⚡ Improve management kit stability and create_app inference

### Documentation

- 📝 Update README formatting and structure

### Internal

- 👷 Update GitHub workflows and add `Root CI` ([#14](https://github.com/mindoffwork/django-mindoff/pull/14))
- 🐛 Fix token issue to write protected branch by actions ([#12](https://github.com/mindoffwork/django-mindoff/pull/12))
- 🔧 Update CI/CD workflows, PR title lint, and changelog automation
- ♻️ Remove deprecated manager features (organize init/py, build)

## v0.1.3

### Fixes

- 🐛 Fix test suite for release readiness

### Internal

- 🔧 Update CI workflow

## v0.1.2

### Features

- ✨ Add API versioning support and routing updates

### Fixes

- 🔒 Add CSRF-exempt defaults for generated URLs

### Internal

- 🚀 Release initial PyPI package (alpha)
- 📦 Update build/manifest handling and packaging metadata behavior
- 🔧 Add component `init.py` files across components
- 🔧 Refresh CI workflows

## Notes

- All notable changes to **Django Mindoff** are documented in [Changelog](https://github.com/mindoffwork/django-mindoff/blob/root/CHANGELOG.md).
- For Released versions, see [Releases](https://github.com/mindoffwork/django-mindoff/releases)
- Packaging and project metadata are available in `pyproject.toml`.
