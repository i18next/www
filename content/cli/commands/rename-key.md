---
description: "Rename a key in your code and in every translation file in one step."
---

# rename-key

Renames a translation key in your source files and in every translation file.

```bash
npx i18next-cli rename-key <oldKey> <newKey> [options]
```

The plural forms of the key move with it (`cart.item_one`, `place_ordinal_one`, nested or flat, with your
`pluralSeparator`), and so do its context forms for the context values your code uses (`friend_male` and
`friend_male_one` for `t('friend', { context: 'male' })`, every value of a dynamic context). A key that only starts the
same way (`friend_list`) stays. Without `outputFormat`, each translation file keeps the format of its path (`.ts`,
`.yaml`, `.json`).

In your code, the command renames the `t()` calls and `<Trans>` components that read the key, with the namespace and
`keyPrefix` of their `useTranslation`. When the key moves to another namespace, their `ns` is added, changed or removed.

Without a namespace on the command line, the key is renamed in every namespace that has it. To rename it in one
namespace only, name it: `common:title`.

Since 1.100.1, what it can't rename safely is listed at the end with file and line, so you can check it by hand: a key in
a variable (`t(KEY)`), an `ns` it can't read (`{ ns: props.ns }`) or, when you rename `title`, a `t()` call that names
another namespace itself (`{ ns: 'common' }`). Do that before you run [`extract`](extract.md) again: it adds the old key
back for as long as your code uses it.

## Options

- `--dry-run`: Preview changes without modifying any files

## Examples

```bash
# Basic rename
npx i18next-cli rename-key "old.key" "new.key"

# With namespace prefix
npx i18next-cli rename-key "common:button.submit" "common:button.save"

# Preview changes without modifying files
npx i18next-cli rename-key "old.key" "new.key" --dry-run

# Refactor from mnemonic ID to meaningful key
npx i18next-cli rename-key "Invalid username or password" \
  "login.form.invalid-credentials"
```
