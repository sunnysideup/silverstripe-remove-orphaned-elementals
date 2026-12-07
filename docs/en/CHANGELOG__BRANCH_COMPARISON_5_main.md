# Breaking changes: 5 -> main

Compared: `5` (e22218f) -> `main` (5467a64), generated 2026-12-07.

## Summary

The module now requires Silverstripe framework 6 and admin 3, and the `RemoveOrphanedElements` build task was rewritten to the new Silverstripe 6 command-style task API with a different invocation.

## Breaking changes

### PHP

- `Sunnysideup\RemoveOrphanedElementals\RemoveOrphanedElements`: the `run($request)` method is replaced by `protected execute(InputInterface $input, PolyOutput $output): int`. Code calling or overriding `run()` will break. Move the logic to `execute()`.
- The task is no longer run through `dev/tasks/remove-orphaned-elements` (web or `sake dev/tasks/...`). Run it with `vendor/bin/sake tasks:remove-orphaned-elements --confirm` (shortcut `-c`). The old `?confirm=1` and `confirm=1` arguments no longer work. Update scripts and cron jobs.
- Removed config static `$segment`; replaced by `protected static string $commandName`. Any config or code that sets or reads `segment` for this task must be changed.
- Removed property `$enabled`; replaced by the config static `private static bool $is_enabled`. Update any config that sets `enabled`.
- `$title` is now typed `protected string`. `$description` is now `protected static string`. Subclasses must use matching declarations.
- Output behaviour changed: output now goes through `PolyOutput` instead of `echo` and `DB::alteration_message`. The task now returns `Command::FAILURE` when `--confirm` is used outside the CLI, and `Command::SUCCESS` otherwise.
- New `getOptions()` defines the `confirm` option.

### Composer

- `silverstripe/framework` raised from `^5.0` to `^6.3.10`. The module no longer installs on Silverstripe 5.
- `silverstripe/admin` raised from `^2.0` to `^3.0`.
- All `require-dev` packages were removed (phpunit, php_codesniffer, silverstripe/standards, phpstan/extension-installer, ideannotator, sswebpack_engine_only). Anyone relying on these through this module's dev setup must require them directly.
