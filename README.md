# codespell-blood

Finds and corrects common misspellings in text files. A port of [codespell](https://github.com/codespell-project/codespell)
2.4.3 written only in [Blood](https://github.com/anomalyco/blood). It has the same dictionaries, output and exit codes,
and is one program file that needs no Python.

Blood is an early pre-alpha language, so expect rough edges. Commit your work before you use `-w`.

> **Not a full copy yet.** This first version does part of what codespell does. The goal is an exact copy, and the missing parts
> are listed below.

## Build

Needs Blood 0.0.23 on Apple silicon and the Xcode Command Line Tools.

```sh
blood test .
blood build spell.main -o codespell-blood
```

## Use

```sh
codespell-blood                          # check the current folder
codespell-blood -w docs README.md        # correct files in place
codespell-blood -S '*.svg,node_modules' -L 'nd,crate'
git log -1 --format=%B | codespell-blood -
```

It ends with 0 when nothing is left to report and 65 when something is. `codespell-blood --help` lists every option.
Settings are also read from `setup.cfg`, `.codespellrc` and `pyproject.toml`, and `codespell:ignore` comments work.

## Missing

- `--interactive`, `--regex`, `--uri-regex`, `--ignore-multiline-regex` and `--hard-encoding-detection`. Using one, also in a
  config file, is refused with exit status 2.
- Reading options from a file with `@FILE`.

## Different

- Help and most error messages have other words.
- Where the original stops with a Python error, such as for a read-only file with `-w`, this prints one line and also
  ends with 1. After a file that can't be written it goes on with the next one.
- `--ignore-regex` uses Blood's regex package, so unusual patterns can be refused or match differently.
- File names that are not UTF-8 are left out.

## Measured

Apple silicon, median of three runs on a busy machine, so times are approximate. Memory is the peak footprint. The original is
codespell 2.4.3 on Python 3.15.

| Input | codespell | codespell-blood |
|---|---|---|
| `--version` | 0.04 s, 16.5 MB | under 0.01 s, 1.2 MB |
| 2 KB file | 0.06 s, 32.9 MB | under 0.01 s, 2.3 MB |
| 1 MB file | 0.10 s, 34.5 MB | under 0.01 s, 3.4 MB |
| 40 MB file | 1.78 s, 126.0 MB | 0.15 s, 44.2 MB |
| 40 MB file with `-w` | 1.76 s, 125.6 MB | 0.13 s, 45.8 MB |
| 40 MB file in ISO-8859-1 | 2.09 s, 125.3 MB | 0.23 s, 84.3 MB |
| Folder of 25 MB | 1.20 s, 34.8 MB | 0.09 s, 3.8 MB |

A whole file is held in memory while it is checked, so memory grows with the largest file.

## Credit and licence

codespell is Copyright (C) 2010-2011 Lucas De Marchi and Copyright (C) 2011 ProFUSION embedded systems, with work by many
contributors. This port follows its code and is under the same licence, [GPL version 2](LICENSE) only, without any warranty.
It is not made or endorsed by the codespell project.

The dictionaries in `dictionary.blood` are codespell's, unchanged. They are derivative works of English Wikipedia and are
under the [Creative Commons Attribution-ShareAlike 3.0 licence](LICENSE-DICTIONARY), not the GPL.

Part of Mac on Blood.
