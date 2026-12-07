# Translate Monekin

The app's translations live in [json/](json/). `en.json` is the base locale. Other files use language codes such as `es.json` and `fr.json`, or a language and region such as `pt-BR.json`.

## Edit a translation

1. Open the JSON file for the language you want to update. To start a new locale, copy `en.json` into a file named for the locale.
2. Translate the values. Keep the keys, JSON structure, and placeholders such as `{{name}}` intact.
3. Run `dart run slang` from the repository root to regenerate the translations. Check your edits in the app, especially where a longer label may wrap or where text changes with a count.
4. Open a pull request with the JSON changes. See the [code contribution guide](../../docs/CODE_CONTRIBUTING.md).

The [helper for missing translations](scripts/translate-missing/README.md) can help with larger updates. Use the [local setup guide](../../docs/RUN_THE_CODE_LOCALLY.md) to run the app from source.
