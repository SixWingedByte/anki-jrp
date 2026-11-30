# Licenses and Data Sources

The add-on's code is licensed under the GNU General Public License v3 (see
`LICENSE`). The packages also contain the following third-party data and
software, which keep their own licenses. Which of them a package contains
depends on the package: `lite` has none of them, `no-dictionary` has
everything except IPAdic, and `full` has everything.

## Word variants (`data/variants.xz`)

This package uses the
[JMdict](https://www.edrdg.org/wiki/index.php/JMdict-EDICT_Dictionary_Project)
dictionary file. This file is the property of the
[Electronic Dictionary Research and Development Group](https://www.edrdg.org/),
and is used in conformance with the Group's
[licence](https://www.edrdg.org/edrdg/licence.html).

JMdict is licensed under the
[Creative Commons Attribution-ShareAlike 4.0 International license](https://creativecommons.org/licenses/by-sa/4.0/)
(CC BY-SA 4.0). `variants.xz` is an adaptation of it: the add-on extracts the
written forms and readings of each entry and converts them to its own format.
It's licensed under CC BY-SA 4.0 as well. The JMdict version it was built from
is named in the file's first line.

## Pitch accents (`data/accents.xz`)

`accents.xz` combines two sources. The source of every entry is marked in the
file's last column.

- **Kanjium** (marked `Ｋ`), from <https://github.com/mifunetoshiro/kanjium>,
  licensed under
  [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). The add-on
  converts the data to its own format and merges it with the data below.
  "The pitch accent notation, verb particle data, phonetics, homonyms and other
  additions or modifications to EDICT, KANJIDIC or KRADFILE were provided by
  Uros O. through his free database."
- **Migaku Japanese add-on** (all other marks), the pitch accent data compiled
  by Yoga for the
  [Migaku Japanese add-on](https://github.com/migaku-official/Migaku-Japanese-Addon)
  (© Migaku ltd.), as included in
  [Ben Kerman's add-on](https://github.com/Ben-Kerman/anki-jrp) up to version
  0.2. It's based on NHKアクセント (1998, `日`), 大辞林 第二版 (`林`),
  新明解 第五版 (`新`), 和独辞典 (`和`) and manual changes
  (`Ｍ`). Its license isn't clearly stated by its authors; it's included here
  as it was in the Migaku and Ben Kerman add-ons, and the CC BY-SA license
  above covers only the Kanjium entries.

## MeCab (`bin/`, `lib/`)

[MeCab](https://taku910.github.io/mecab/) is © Taku Kudo and Nippon Telegraph
and Telephone Corporation and available under the GPL, the LGPL or the BSD
license; the add-on uses it under the BSD license, whose text is in
`lib/LICENSE.mecab` and applies to `bin/mecab.exe` and `bin/libmecab.dll` as
well. The libraries in `lib/` are taken from
[fugashi](https://github.com/polm/fugashi) (© Paul O'Leary McCann, MIT license,
see `lib/LICENSE.fugashi`).

## IPAdic (`data/ipadic/`)

The MeCab dictionary IPAdic is © Nara Institute of Science and Technology and
partly based on ICOT Free Software. Its license, which has to accompany every
copy, is in `data/ipadic/COPYING`.
