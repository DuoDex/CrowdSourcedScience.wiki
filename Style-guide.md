# Style guide for science reports

To keep the reports consistent with each other and with the stock game texts, please follow these rules.

## Format
* One report per line: `<Key>* = <text>`. General reports use `default = <text>`.
* Put an empty line after every group of identical keys:
  ```
  MunSrfLandedMidlands* = First report.
  MunSrfLandedMidlands* = Second report.

  MunSrfLandedLowlands* = Another report.
  ```
* Placeholders for keys without a report are commented out and stay together without empty lines: `//MunSrfLandedPoles* =`.
* Indent report lines with 8 spaces, no tabs.
* Every report ends with a punctuation mark: `.`, `!` or `?` (see *Quotes* for reports that end with a quote).
* No trailing spaces at the end of a line.
* Use plain ASCII characters only: straight quotes (`'` and `"`), three dots (`...`) instead of an ellipsis character, no smart quotes or special symbols. The degree sign (`°`), the delta sign (`∆`) and the arrow (`→`) are the only exceptions.
* Do not add a report that already exists for the same key, and avoid copying the same report to many keys. A report that fits everywhere belongs in `default` instead.

## Keys and situations
* Keys are case-sensitive and must match the game exactly: `<Body><Situation><Biome>*`, e.g. `MunSrfLandedMidlands*`, `KerbinInSpaceLow*`. The biome is the in-game biome name without spaces (`Farside Basin` becomes `FarsideBasin`).
* Situations are `SrfLanded`, `SrfSplashed`, `FlyingLow`, `FlyingHigh`, `InSpaceLow` and `InSpaceHigh`. Only use situations that exist on the body (no `Flying` without an atmosphere, no `SrfSplashed` without liquid) and that the experiment allows.
* Not every experiment uses the biome in every situation. When it does not, only the key without a biome is used, e.g. `KerbinFlyingHigh*` instead of `KerbinFlyingHighGrasslands*`. Check the `situationMask` and `biomeMask` of the experiment in the stock `ScienceDefs.cfg`.
* Mini biomes (the KSC buildings, the Island Airfield, Woomerang, the Desert Airfield and so on) only count while the vessel is landed. Use them with `SrfLanded` and `SrfSplashed` only. Keys for flying or in space above a mini biome are technically possible, but depend on timing and luck, so they are kept as commented-out placeholders with an explanation above them.

## Spelling
* Use American English: *color*, *analyze*, *realize*, *center*, *vapor*, *aluminum*.
* Exceptions, as in the stock game: always write *grey*, *towards*, *upwards* and *downwards*. *Upward* and *downward* without an *s* are only used as an adjective (*an upward-facing panel*).
* Write *OK*, not *Ok* or *Okay*.
* No hyphen after an adverb ending in *-ly*: *statically charged*, *uniquely shaped*.

## Names and capitalization
* The star is **the Sun**, as in the stock game. Do not use *Kerbol*. Compounds stay lowercase: *sun visor*, *sun tan*, *sunglasses*.
* **the Goo**: lowercase *the* in the middle of a sentence, capital *G*. *Mystery Goo* may be used as the full name. Lowercase *goo* only for goo in general (*a puddle of goo*).
* **Munar** (the adjective for the Mun) is always capitalized.
* **Mission Control** is always capitalized.
* **Kerbal**, **Kerbals** and **Kerbalkind** are always capitalized.

## Punctuation
* **Quotes**: use double quotes `"..."` for speech, notes and quoted words. Use single quotes only for a quote inside a quote: `"What'll I say? 'Hi! Hi, Sun!'"`.
* **Punctuation and closing quotes**: if the quote is a full sentence, its punctuation goes inside (`"We have burritos."`). If it is a word or a phrase, the punctuation goes outside (`The reading says "Hurricane".`).
* **Ellipsis**: always exactly three dots, with no space before and a space after when the sentence continues: `It looks... curvy.` The only exception is an interrupted single word: `some...thing`.
* **Dash**: use a hyphen with spaces ` - ` as a dash. A hyphen without spaces is only for compound words (*life-or-death*, *medium-hot*).
* **Exclamation and question marks**: use one at a time. `?!` is the only allowed combination; no `!!`, `??` or `!?`.

## Tone
* Reports are preferably written in the second person and present tense: *You notice...*, *The Goo seems...*. Short reports work best.
* Humor, dialogue, `*actions*` and CAPITALS for shouting or display text are welcome, as long as the rules above are followed.
