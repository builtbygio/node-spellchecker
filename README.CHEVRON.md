# spellchecker (Chevron)

**Required exports** (spell-check package): `isMisspelled`, `checkSpelling`,
`checkSpellingAsync`, `setDictionary`, `add`, `remove`,
`getCorrectionsForMisspelling`, `getAvailableDictionaries`,
`getDictionaryPath`, `Spellchecker`, and the hunspell/system mode constants.

Dictionaries live under `vendor/hunspell_dictionaries` and must resolve
inside `app.asar.unpacked` when packaged.
