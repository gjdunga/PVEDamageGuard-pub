# Support

PVE Damage Guard is free software under GPL-3.0. Support is best-effort and
provided by the maintainer.

## Where to get help

- **Bug reports and feature requests:** open an issue at
  [github.com/gjdunga/PVEDamageGuard-pub/issues](https://github.com/gjdunga/PVEDamageGuard-pub/issues).
- **Codefling listing support thread:** linked from the Codefling listing once
  the free listing is published.
- **Security reports:** email `gjdunga@dstaftn.net` privately. Do not open a
  public issue for a security vulnerability.

## Before opening an issue

Run these and include the output:

1. `/pdg` — full status block.
2. `/pdg selftest` — type-resolution check.
3. `/pdg validate` — config validation.
4. `oxide.plugins` (or `c.plugins` on Carbon) — list of loaded plugins.
5. The exact reproduction steps: the command, entity, config field, and
   unexpected outcome.
6. The plugin version, Oxide/Carbon version, and Rust server build.

For a damage calculation question, attach:

7. `/pdg test` aimed at the entity.
8. `/pdg test fire <DamageType> <amount>` dry-run output.

For a CUI rendering problem, attach a screenshot and the screen resolution.

## Response targets

These are best-effort targets, not a paid support guarantee:

- **Critical** (plugin will not load, data loss, crash attributable to the plugin,
  or security issue): acknowledged as soon as possible, target 48 hours.
- **Standard bugs:** target 7 days.
- **Feature requests:** reviewed monthly with the next minor release.

Out of scope: general server administration, gameplay design advice, custom
one-off configurations, bugs in other plugins, and private consulting. Point at
`INSTALL.md` and `docs/` for configuration help.

## Translations

The plugin ships 8 locales: `en`, `es`, `ru`, `la`, `zh-CN`, `de`, `fr`, `pt`.
Translations can be improved by pull request. Each locale file must keep the
same keys and placeholders as `oxide/lang/en/PVEDamageGuard.json`.

## License

GPL-3.0. See [LICENSE](LICENSE).
