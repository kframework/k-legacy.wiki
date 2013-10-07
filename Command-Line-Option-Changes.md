The command line options for kompile, krun, kast and ktest have significantly changed from the version 'jenkins-k-framework-git-359'. A list of changes is as follows:

### kompile

| Old options                       | New options                   |
| --------------------------------- | ----------------------------- |
| `-addTopCell`                     | `--add-top-cell`              |
| `-c,--compile`                    | _Removed_                       |
| `-check <arg>`                    | _Removed_                       |
| `-def,--definition <arg>`         | _Removed_                       |
| `-doc,--documentation`            | _Removed_                       |
| `-fastKast`                       | `--fast-kast`                 |
| `-h,--help`                       | Same                          |
| `-html`                           | `--backend html`              |
| `-k,--kcells <arg>`               | `--kcells <string>`           |
| `-kexp`                           | _Removed_                       |
| `-l,--lang <arg>`                 | `--main-module <string>`      |
| `-latex`                          | `--backend latex`             |
| `-lib <arg>`                      | Same                          |
| `-loud`                           | Same _(To be removed)_                         |
| `-m,--maudify`                    | _Removed_                       |
| `-ml,--matching-logic`            | `--backend java`              |
| `-nofile,--nofilename`            | _Removed_                       |
| `-nosmt`                          | _Removed_                    |
| `-o,--output <arg>`               | `-d,--directory <dir>`        |
| `-pdf`                            | `--backend pdf`               |
| `-smt`                            | `--smt <[z3 none]>`            |
| `-sortCells`                      | `--sort-cells`                |
| `-step,--step <arg>`              | `--step <string>`             |
| `-style <arg>`                    | `--doc-style <string/file>`   |
| `-supercool <arg>`                | Same                          |
| `-superheat <arg>`                | Same                          |
| `-symbolic`                       | `--backend symbolic`          |
| `-symeq,--symbolic-equality`      | _Removed_                       |
| `-synmod,--syntax-module <arg>`   | `--syntax-module <string>`    |
| `-transition <arg>`               | Same                          |
| `-unparse`                        | `--backend unparse`           |
| `-v,--verbose`                    | Same                          |
| `-version`                        | Same                          |
| `-w,--warnings <arg>`             | Same                          |
| `-xml`                            | _Removed_                       |

### krun

| Old options                      | New options                   |
| -------------------------------- | ----------------------------- |
| `-h,--help`                      | Same                          |
| `-?`                             | _Removed_                       |
| `-v,--version`                   | `--version`                   |
| `-verbose`                       | `-v,--verbose`                |
| `-fastKast`                      | `--fast-kast`                 |
| `--pgm <FILE>`                   | _Removed_                       |
| `--k-definition <FILE>`          | _Removed_                       |
| `--main-module <STRING>`         | Same                          |
| `--syntax-module <STRING>`       | Same                          |
| `--parser <STRING>`              | Same                          |
| `--cfg-parser <STRING>`          | `--config-var-parser <string>`                          |
| `--io`                           | `--io <[on off]>`                          |
| `--no-io`                        | _Removed_                          |
| `--statistics`                   | `--statistics <[on off]>`                          |
| `--no-statistics`                | _Removed_                          |
| `--color`                        | `--color <[on off]>`                          |
| `--no-color`                     | _Removed_                          |
| `--parens`                       | `--parens <[greedy smart]>`   |
| `--no-parens`                    | _Removed_                       |
| `--term <STRING>`                | Same                          |
| `--compiled-def <FILE>`          | `-d,--directory <dir>`        |
| `--do-search`                    | _Removed_                       |
| `--no-do-search`                 | _Removed_                       |
| `--maude-cmd <STRING>`           | Same     _(To be changed)_                       |
| `--pattern <STRING>`             | Same                          |
| `--bound <STRING>`               | Same                          |
| `--depth <STRING>`               | Same                          |
| `--graph`                        | Same                          |
| `--output-mode <STRING>`         | Same   _(To be changed)_                       |
| `--log-io`                       | `--log-io <[on off]>`                          |
| `--no-log-io`                    | _Removed_                          |
| `--output <FILE>`                | Same   _(To be changed)_                       |
| `--search`                       | Same                          |
| `--search-final`                 | Same                          |
| `--search-all`                   | Same                          |
| `--search-one-step`              | Same                          |
| `--search-one-or-more-steps`     | Same                          |
| `--config`                       | `--output_mode pretty`        |
| `--no-config`                    | _Removed_                       |
| `--deleteTempDir`                | _Removed_                       |
| `--no-deleteTempDir`             | _Removed_                       |
| `--trace`                        | Same                          |
| `--profile`                      | Same                          |
| `--debug`                        | Same                          |
| `--debug-gui`                    | Same                          |
| `--ltlmc <FILE/STRING>`          | Same                          |
| `-c <name=value>`                | `-c,--config-var <name=value>`    |
| `--backend <STRING>`             | Same  _(To be removed)_                        |
| `--prove <FILE>`                 | Same                          |
| `--smt <arg>`                    | Same                          |
| `--generate-tests`               | Same                          |

### kast

| Old options                       | New options                   |
| --------------------------------- | ----------------------------- |
| `-auxtabsize <arg>`               | `--aux-tabsize <num>`         |
| `-binaryParser <arg>`             | `--parser binary`  _(To be changed)_            |
| `--compiled-def <arg>`            | `-d,--directory <dir>`        |
| `-e,--expression <arg>`           | Same                          |
| `-fastKast`                       | `--fast-kast`                 |
| `-groundParser`                   | `--parser ground`             |
| `-h,--help`                       | Same                          |
| `--k-definition <arg>`            | _Removed_                       |
| `-maxwidth <arg>`                 | Same                          |
| `-nextline`                       | Same                          |
| `-nofile,--nofilename`            | _Removed_                       |
| `-pgm,--program <arg>`            | _Removed_                       |
| `-pretty`                         | Same                          |
| `-ruleParser`                     | `--parser rule`               |
| `-sort <arg>`                     | Same                          |
| `-tabsize <arg>`                  | Same                          |
| `-v,--verbose`                    | Same                          |
| `-version`                        | Same                          |

### ktest

| Old options                       | New options                   |
| --------------------------------- | ----------------------------- |
| `-config <arg>`                   | Same                          |
| `-def,--definition <arg>`         | `-d,--definition <file/dir>`  |
| `-exclude <arg>`                  | Same                          |
| `-extensions <arg>`               | Same                          |
| `-h,--help`                       | Same                          |
| `-programs <arg>`                 | Same                          |
| `-results <arg>`                  | Same                          |
| `-skip <arg>`                     | Same                          |
| `-threads <arg>`                  | Same                          |
| `-v,--verbose`                    | Same                          |
| `-version`                        | Same                          |
