# Changelog

How these standards came about, and changes since publication. Dates marked *(maintainer's notes)* come from
private notes and are not publicly checkable; the rest can be checked in this repository or in the projects'
commit histories.

- **23 October 2026:** the plugin build standard was first written down: repository layout, Visual Studio
  project settings, vcpkg, code conventions and licensing. *(maintainer's notes)* Public check: the first
  commit of [SpawnControl](https://github.com/bushome/SpawnControl) (`194d4dd`) already follows the
  layout, and GitHub records the repository as created and made public on 26 October 2026 at 04:56 UTC
  ([API](https://api.github.com/repos/bushome/SpawnControl)).
- **17 November 2026:** the standard moved into the maintainer's notes repository, where later revisions are
  tracked. *(maintainer's notes)*
- **10 December 2026:** the C++ resource-ownership (RAII) rules in section 3 of [STANDARDS.md](STANDARDS.md)
  were adopted, together with the `PluginGuards.h` and `MysqlGuards.h` headers and their tests.
  *(maintainer's notes)*
- **10–14 December 2026:** the in-house server plugins were migrated to the RAII rules. The migration commits
  are in each plugin's history.
- **15 December 2026:** the standards were published in this repository, and each project's README now links
  to them.

- **18 December 2026:** expanded the database outage rule into explicit startup/runtime degradation,
  automatic recovery, data-integrity and administrator notification requirements, with isolated failure-mode
  testing as a release gate for affected external dependencies.

Later changes are added here with the date, what changed and why.
