# i18n demo — AntennaPod (Android) English→Russian

Forge demo output from the **Supergrow translation skill**: an agent enters an OSS app's codebase, machine-translates a slice of its English base catalog into a target locale, and opens a reviewable PR.

- **Gold app:** [AntennaPod](https://github.com/AntennaPod/AntennaPod) (Android)
- **Format:** `res/values-*/strings.xml` — `<string>` + `<plurals>`, `%1$s` positional placeholders
- **Target locale:** Russian (`ru`)
- **Slice:** 223 keys = 204 strings + 19 plurals (representative slice, not a full app translation)

## The PR

`main` holds the English base catalog (`res/values/strings.xml`). The branch `add-russian-ru` adds the generated Russian catalog (`res/values-ru/strings.xml`), so the PR diff is exactly the new locale file.

## Forge result

- **Gate score:** peaked 93/100 (trend 90→93→82; the dip to 82 was a script false-positive, since fixed)
- **Mechanics verified:** `--all` → exit 0 (key parity + `%1$s` placeholder parity + plural-category parity between `en` and `ru`)

## What the worker learned

- All 19 plurals expanded to the **full Russian CLDR categories**: `one` / `few` / `many` / `other`
- Slavic `other` category uses the **genitive plural** form
- Native Russian guillemets: «…»
- `translatable="false"` entries (e.g. `provider_authority`) left untranslated
