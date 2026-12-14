# Contributing / Участие

* Work on `main`; no force-push.
* Commit format: `type(scope): summary` (feat, fix, perf, refactor, docs, test, build, ci, sec, revert); `!` or `BREAKING CHANGE:` for incompatible changes.
* Before a commit: the touched crate builds; for kernel, bootloader and drivers run a QEMU test; no secrets or private keys in the change.
* Add a line to `CHANGELOG.md` under *Unreleased* for user-visible changes.
* Full rules: `plumdocs/release/RELEASE-PROCESS.md`.

* Работа в `main`, без force-push. Формат коммитов выше. Перед коммитом: крейт собирается, для ядра/загрузчика/драйверов тест QEMU, в изменении нет секретов и ключей.
* Видимые изменения записывайте в `CHANGELOG.md` в раздел *Unreleased*. Правила: `plumdocs/release/RELEASE-PROCESS.md`.
