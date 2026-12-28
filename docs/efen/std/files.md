# `std::files`: пути и временные файлы

[Документация](../README.md) · [Другая программа](process.md) · [Время](time.md)

Чтение, запись, папки и копии описаны в
[документе библиотеки](https://github.com/efen-lang/std/blob/main/docs/files.md). Здесь — части пути и временные файлы.

```efen
use std::files

let path = "reports/2026/sales.csv"
fileName(path)                               // "sales.csv"
fileExtension(path)                          // "csv"
parentFolder(path)                           // "reports/2026"
normalizePath("reports/../data/./sales.csv") // "data/sales.csv"

let work = createTemporaryFolder()           // "/tmp/efen-5f0c…"
defer removeFolder(work, contents: true)
writeFile(joinPath(work, "part.txt"), "черновик")
```

## Части пути

```efen
fn fileName(path: String) -> String?         // последнее имя
fn fileExtension(path: String) -> String?    // после последней точки имени, без точки
fn parentFolder(path: String) -> String?     // папка, в которой оно лежит
fn joinPath(folder: String, name: String) -> String
```

| `path` | `fileName` | `fileExtension` | `parentFolder` |
|---|---|---|---|
| `src/main.efen` | `main.efen` | `efen` | `src` |
| `notes.txt` | `notes.txt` | `txt` | `.` |
| `data.tar.gz` | `data.tar.gz` | `gz` | `.` |
| `.bashrc` | `.bashrc` | `null` | `.` |
| `notes.` | `notes.` | пустая строка | `.` |
| `/etc/` | `etc` | `null` | `/` |
| `/`, `.`, `..`, `a/..`, пустая строка | `null` | `null` | `null` |

- Эти функции читают только текст пути. Диск они не трогают, и файла может не быть.
- Папка файла без папки в пути — `.`, а не пустая строка: её принимают `listFolder`, `ensureFolder` и все остальные.
- У пути, который кончается на `..`, имени в тексте нет: куда он ведёт, знает только диск.
- Подъём по папкам кончается сам: от `/etc/ssh` — `/etc`, `/`, `null`.

## Полный и простой путь

```efen
fn isAbsolutePath(path: String) -> Bool
fn absolutePath(path: String) -> String throws IOError
fn normalizePath(path: String) -> String
```

- `absolutePath("notes.txt")` ставит впереди папку, в которой работает программа: `/home/anna/notes.txt`. Больше он ничего
  не меняет: `..` остаётся, абсолютный путь возвращается как был. Пустой путь — `BadPath`. Если рабочую папку уже удалили —
  `FileNotFound`; если в её имени не UTF-8 — `OtherIOError`.
- `normalizePath` убирает из текста `.`, лишние `/` и пары `имя/..`: `a/../b` — `b`, `./a//b/` — `a/b`, `../a` — `../a`,
  `/../a` — `/a`, `a/..` — `.`. Пустая строка остаётся пустой.
- `normalizePath` не смотрит на диск. Если `a` — ссылка на папку в другом месте, `a/../b` и `b` — разные файлы. Поэтому
  `absolutePath` сам его не зовёт.

## Временный файл и временная папка

```efen
fn createTemporaryFile -> String throws IOError                             // пустой файл, его путь
fn createTemporaryFolder(folder: String? = null) -> String throws IOError   // пустая папка, её путь
```

Готовый файл пишут во временной папке рядом с его местом и потом переносят:

```efen
let work = createTemporaryFolder(folder: "site")          // "site/efen-5f0c…"
defer removeFolder(work, contents: true)
let page = joinPath(work, "index.html")
writeFile(page, text)
moveFile(page, "site/index.html", replace: true)          // папка work пуста, и defer её удалит
```

- Имя случайное, `efen-` и 16 цифр. Файл или папку создаёт сам вызов, чужих он не берёт. Читать и писать там может только
  пользователь программы.
- Место — папка из переменной `TMPDIR`, а без неё `/tmp`. Другое место для временной папки называет `folder`: `moveFile`
  работает внутри одной файловой системы, поэтому папку для переноса создают рядом с целью.
- Права «только пользователь» есть у самого временного файла и у папки. Файл, который программа создала в этой папке,
  получает обычные права, поэтому после переноса его прочтут все, кому можно.
- **Удаляет программа.** Библиотека сама не удаляет ничего: ни в конце функции, ни в конце программы. Строка `defer` сразу
  после создания удаляет на каждом выходе из функции, и при исключении тоже. Если программу убили или она вызвала `exit`,
  файл остаётся; `/tmp` со временем чистит система.
- Файл с нужным именем или расширением создают во временной папке.

## Путь — это `String`

Отдельного типа `Path` нет, как и в Go: иначе каждый вызов писал бы `readFile(Path("a.txt"))`. Когда язык научится
превращать строку в `Path` на входе в функцию, параметры смогут сменить тип, а вызовы останутся прежними. Имя файла в Linux
может быть не UTF-8, и такое имя строкой не записать; его судьбу решает `FolderEntry` в документе библиотеки.

## Windows

Правила берёт та система, для которой собрана программа. В Linux `\` — обычная буква имени.

| Путь | В Windows |
|---|---|
| `a\b`, `a/b` | оба знака делят путь; `joinPath` и `normalizePath` пишут `\` |
| `C:\a`, `\\server\share\a` | абсолютные; `C:\` и `\\server\share\` — корни, имени и папки у них нет |
| `C:a`, `\a` | не абсолютные: первый идёт от рабочей папки диска `C:`, второй — от корня рабочего диска |

Временная папка там — та, которую называет система (`GetTempPath2`).

## Чего нет в первой версии

Имя без расширения и замена расширения; путь от одной папки до другой; настоящий путь через все ссылки (`realpath`);
разбор пути на список имён; шаблоны `*.txt`; временный файл без имени.
