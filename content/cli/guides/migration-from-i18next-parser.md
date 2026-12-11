---
description: "Move from i18next-parser to i18next-cli, with the configuration converted for you."
---

# Migration from i18next-parser

Convert your `i18next-parser.config.js`:

```bash
npx i18next-cli migrate-config
```

This will:
- Convert your existing configuration to the new format
- Map old options to new equivalents
- Preserve custom settings where possible
- Create a new `i18next.config.ts` file

Carried over (since i18next-cli 1.96.0, earlier versions dropped several of these): `locales`, `input`, `output`, `defaultNamespace`, `keySeparator`, `namespaceSeparator`, `contextSeparator`, `pluralSeparator` (`false` becomes `disablePlurals: true`), `indentation`, `keepRemoved` (as `removeUnusedKeys: false`), the key order (`sort: false` unless the parser config sorted), and the lexers' `functions`, `componentFunctions` and `namespaceFunctions`, next to `t`, `Trans` and `useTranslation`.

Not carried over, with a warning where it matters:
- a `keepRemoved` pattern list: convert it to `extract.preservePatterns` by hand (globs with `*`, not regexes)
- `_old` catalogs (`createOldCatalogs`): move existing `_old` files out of the output folder
- `failOnUpdate`: use `extract --ci` instead
- `customValueTemplate`, `resetDefaultValueLocale`, a function `defaultValue`, `lineEnding`, `yamlOptions`, `failOnWarnings`, and the HTML and Handlebars lexers

i18next-parser used the namespace of `withTranslation('ns')` and `<Translation ns="ns">` as the default for the whole file. i18next-cli applies it, with the `keyPrefix`, only to the `t` they pass (since i18next-cli 1.98.0, earlier versions ignored both): the `t` prop of a component wrapped in the same file, and the first parameter of the render function. Other `t()` calls in such a file, also in a helper or child component that gets this `t` passed on, go to the default namespace: name the namespace in the call (`t('ns:key')` or an `ns` option), type that `t` as `TFunction<'ns'>`, or use `useTranslation('ns')` there. See [Supported patterns](../reference/supported-patterns.md).

i18next-cli needs Node.js 22 or newer (i18next-parser also ran on Node.js 18 and 20), so a CI image may need a newer runtime.

{% hint style="warning" %}
Unlike i18next-parser, i18next-cli takes full ownership of the translation files in the output directory. Keep files you manage by hand in another directory or under other names.
{% endhint %}
