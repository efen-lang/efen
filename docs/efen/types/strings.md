# Строки

`String` хранит текст Unicode. Строковые литералы заключаются в двойные
кавычки, а отдельные символы типа `Char` — в одинарные.

## Строковые литералы

### Обычные строки

Строки заключаются в двойные кавычки `"`:

```efen
let message = "Hello, World!"
let name = "Alice"
let greeting = "Привет, мир!"
```

### Символьные литералы

Одиночные символы заключаются в одинарные кавычки:

```efen
let ch: Char = 'A'
let letter = 'Ж'
let digit = '5'
```

## Интерполяция строк

**Интерполяция** подставляет результат выражения в строку. Выражение
записывается внутри `${ }`, например `${user.name}`:

```efen
var name: String = "Мир"
var greeting: String = "Привет, ${name}!"
print(greeting) // Выведет: Привет, Мир!
```

Интерполяция позволяет вставлять значения переменных, результаты выражений и вызовы функций прямо в строку.

```efen
var a: Int = 5
var b: Int = 10
var result = "Сумма ${a} и ${b} равна ${a + b}."
print(result) // Выведет: Сумма 5 и 10 равна 15.
```

### Сложные выражения в интерполяции

```efen
let user = User(name: "Alice", age: 30)
let info = "Пользователь ${user.name}, возраст ${user.age} лет"

let numbers = [1, 2, 3, 4, 5]
let total = "Сумма: ${numbers.sum()}"

// Выражение может занимать несколько строк
let summary = "Итог: ${
    orders
        .filter => item.isPaid
        .map => item.total
        .sum()
}"
```

В `${ }` стоит одно выражение, без `let`, `var` и нескольких операторов. Промежуточные значения объявляются до строки:

```efen
let result = formatResult(processValue(calculateValue()))
let description = "Результат: ${result}"
```

Так сложное вычисление можно назвать отдельно, а в строке оставить
только подстановку его результата.

<a id="templatestring"></a>

### Строка с переменными `TemplateString`

`"…"` сразу даёт `String`. Префикс `t` даёт `TemplateString`: текст ещё не собран, а куски, имена и значения лежат
отдельно (решение Edmond 2026-12-27). Префикс объявляет сам тип, строит значение метафункция библиотеки `lang`
([префикс с подстановками](../type-aliases.md#префикс-с-подстановками)); `t` виден везде.

```efen
let text = t"open ${path}: code ${code}"

text.text()        // "open a.txt: code 7": новая строка
text.template      // "open {path}: code {code}": постоянный текст, один на место в коде
print(text)        // пишет прямо в буфер вывода, без промежуточной строки
```

Функция принимает любую такую строку и проходит по ней: кусок, имя и значение, кусок. У каждого значения свой тип:

```efen
fn log<P: Parts>(text: read TemplateString<P>) { … }

log(text: t"user ${id} left")
```

Проходит по ней `text.walk(into: reader)`; что делать с частями, решает тип, который соответствует `PartReader`:

```efen
struct Count { var values: Int }

strategy for Count {
    conforms PartReader
    mut fn piece(text: read StringSlice) { }    // текст между значениями; может быть пустым
    mut fn value<T: Interpolatable>(name: read StringSlice, value: read T) { self.values += 1 }
}
```

Фигурная скобка из текста заканчивает кусок, поэтому текст между двумя значениями может прийти несколькими кусками.

- Скрытых копий нет. `${path}` держит место по ссылке, временное значение переносится, `${copy path}` и `${take path}`
  дают строке своё значение. Значение типа `ImplicitlyCopyable`, например число, копируется.
- `TemplateString`, который только передают, памяти не выделяет. Чтобы хранить его в поле или списке, вызывают `keep()`:
  один блок памяти, тип `KeptTemplate`. Строку, которая держит что-то по ссылке, хранить нельзя: ошибка называет
  подстановку, её номер и тип значения, и предлагает `copy` или `take`.

  ```efen
  let kept: KeptTemplate = t"open ${copy path}".keep()

  print(kept)          // "open a.txt": пишет прямо в буфер вывода
  kept.text()          // то же новой строкой
  kept.template()      // "open {path}"

  t"open ${path}".keep()    // ошибка: hole 1 lends a `String`: to keep it, write `${copy …}` or `${take …}`
  ```
- Выражению без имени его пишут: `${total: a + b}`; без имени — ошибка. Два разных выражения с одним именем, `${a.name}` и
  `${b.name}`, — ошибка у второго. Дважды под одним именем стоит только одно и то же место: `${a.name}` и `${a.name}`.
  Вычисленное значение, `${total: a + b}`, пишут один раз: второе вычисление может дать другое.
- Свой `prefix t` программы важнее языкового.
- Имя пишут только под префиксом: в обычной строке `"${total: a + b}"` — ошибка.
- `{` из текста в `template` пишется `{{`, `}` — `}}`.

## Многострочные строки

Многострочные строковые литералы в `Efen` заключаются в тройные кавычки `"""`.

```efen
var multiLineString: String = """
Это многострочная
строка в Efen.
Она может содержать несколько
строк текста.
"""

print(multiLineString)
```

### Отступы в многострочных строках

Компилятор автоматически удаляет общий отступ:

```efen
let code = """
    function hello() {
        console.log("Hello");
    }
    """
// Общий отступ (4 пробела) будет удалён
```

Общий отступ считается по всем строкам текста и по строке с закрывающими кавычками. Поэтому текст, который стоит
правее кавычек, сохраняет лишние пробелы:

```efen
let list = """
        первый
      второй
    """
// "    первый\n  второй"
```

Переводы строки сразу после открывающих кавычек и перед закрывающими в строку не входят.

### Интерполяция в многострочных строках

```efen
let name = "Alice"
let age = 30

let profile = """
    Имя: ${name}
    Возраст: ${age}
    Статус: активен
    """
```

## Экранирование символов

<a id="стандартные-escape-последовательности"></a>

### Стандартные управляющие последовательности

```efen
let newline = "Первая строка\nВторая строка"
let tab = "Колонка1\tКолонка2"
let quote = "Он сказал: \"Привет!\""
let backslash = "Путь: C:\\Users\\Name"
let carriageReturn = "Текст\rНовый текст"
```

### Специальные символы

```efen
let bell = "\a"          // Звуковой сигнал
let backspace = "\b"     // Возврат на символ
let formfeed = "\f"      // Перевод страницы
let nul = "\0"           // Нулевой символ
```

### Unicode-последовательности

```efen
let smile = "\u{1F600}"        // 😀 (emoji)
let copyright = "\u{00A9}"     // ©
let euro = "\u{20AC}"          // €
let heart = "\u{2764}"         // ❤
```

### Экранирование интерполяции

```efen
let literal = "Использовать \${variable} как литерал"
// Выведет: Использовать ${variable} как литерал
```

<a id="raw-строки"></a>

## Строки без обработки управляющих последовательностей

Префикс `r` сохраняет обратные косые черты в тексте. Например, `\n`
в такой строке означает два символа, а не перевод строки:

```efen
let raw = r"C:\Users\Name\Documents"
// Выведет: C:\Users\Name\Documents (без обработки \)

let regex = r"\d+\.\d+"
// Регулярное выражение без двойного экранирования

let path = r#"C:\Program Files\App"#
// Альтернативный синтаксис с # для избежания конфликтов с "
```

## Склейка строк

У строк нет оператора `+`: склейка всегда видна в коде. Новую строку из частей
даёт интерполяция, а `append` дописывает в конец строки, которая уже есть:

```efen
let first = "Hello"
let second = "World"
let result = "${first} ${second}"     // "Hello World", новая строка

var line = "Hello"
line.append(" ")                      // дописывает на месте
line.append(second)                   // "Hello World"
```

`append` — `mut fn` строки: может выделить память, когда строке не хватает, и
тогда ссылки в её буфер умирают. Список частей склеивает `String.concat`:

```efen
let parts = ["Hello", "World", "!"]
let result = String.concat(parts, " ")  // "Hello World !"
```

## Строковые методы

### Длина и проверки

```efen
let text = "Hello, World!"

text.length()         // 13
text.isEmpty()        // false
text.isBlank()        // false (есть не-пробельные символы)

let empty = ""
empty.isEmpty()       // true

let spaces = "   "
spaces.isBlank()      // true
```

### Поиск и проверка содержимого

```efen
let text = "Hello, World!"

text.contains("World")        // true
text.startsWith("Hello")      // true
text.endsWith("!")            // true

text.indexOf("o")             // 4 (первое вхождение)
text.lastIndexOf("o")         // 8 (последнее вхождение)

text.indexOf("xyz")           // null (не найдено)
```

`indexOf` и `lastIndexOf` возвращают `Int?`: `null`, когда вхождения нет (решение Edmond 2026-12-27), как `indexOf`
коллекции.

### Извлечение подстрок

```efen
let text = "Hello, World!"

text.substring(0, 5)          // "Hello"
text.substring(7)             // "World!"

text[0..<5]                    // "Hello" (срез)
text[7..]                     // "World!"

text.slice(start: 0, end: 5)  // "Hello"
```

<a id="срез-строки"></a>

### Срез строки `StringSlice`

У среза строки свой тип, `StringSlice` (решение Edmond 2026-12-25), как `Slice<T>` у массива. Срез ничего не копирует
и памятью не владеет: ссылка на него — два слова, адрес первого байта и число байтов, а источник её — строка. Пока срез
используется, строку нельзя изменить или уничтожить.

```efen
let text = "Привет, мир!"
let part = &text[0..<6]          // &read<text> StringSlice: "Привет"

part.length()                    // 6
part.indexOf("вет")              // 3: позиция считается от начала среза
part == "Привет"                 // true

fn printName(name: String) { print(name) }
printName(name: part)            // ошибка: StringSlice не String
printName(name: copy part)       // копия среза — новая строка
```

- Читать, искать, сравнивать и обходить срез можно теми же методами, что строку. Менять строку через срез нельзя.
- Границы — [позиции символов](#позиция-в-строке). Граница вне строки бросает `BoundsError`, как у срезов массива.
- Срез среза — тоже `StringSlice` с тем же источником.
- Нуля после последнего байта у среза нет, поэтому `cString` среза копирует ([особенности](#особенности)).
- `copy` среза даёт `String`.
- `StringSlice` не `Slice<Byte>` и не `Slice<Char>`: байты потеряли бы, что это текст, а символы занимают разное число
  байтов и слотами не лежат.

### Преобразование регистра

```efen
let text = "Hello, World!"

text.toLowerCase()            // "hello, world!"
text.toUpperCase()            // "HELLO, WORLD!"

text.capitalize()             // "Hello, world!"
text.toTitleCase()            // "Hello, World!"
```

Регистр меняется по полным правилам Unicode, одинаково при любом языке системы. Длина строки при этом может
измениться, а греческая сигма в конце слова получает свою форму. `capitalize` делает заглавным первый символ,
остальные — строчными; `toTitleCase` делает то же с каждым словом между пробельными символами.

```efen
"straße".toUpperCase()        // "STRASSE"
"ΟΔΟΣ".toLowerCase()          // "οδος": в конце слова ς
"it's".toTitleCase()          // "It's"
```

### Удаление пробелов

```efen
let text = "  Hello  "

text.trim()                   // "Hello"
text.trimStart()              // "Hello  "
text.trimEnd()                // "  Hello"

let multispace = "Hello    World"
multispace.trimAll()          // "Hello World" (все множественные пробелы в один)
```

Пробельный символ — любой из 25 символов свойства Unicode White_Space, в том числе табуляция, перевод строки и
неразрывный пробел. `isBlank`, `trim*` и `split()` считают пробелы одинаково. `trimAll` убирает пробельные символы и
по краям, а каждый их промежуток внутри заменяет одним пробелом.

### Замена

`replace` меняет все вхождения слева направо, `replaceFirst` — только первое:

```efen
let text = "Hello, World!"

text.replace("World", "Efen")           // "Hello, Efen!"
text.replace("l", "L")                  // "HeLLo, WorLd!"
text.replaceFirst("o", "0")             // "Hell0, World!"
```

Заменяемый текст не бывает пустым.

### Разделение строк

```efen
let csv = "apple,banana,orange"
let fruits = csv.split(",")             // ["apple", "banana", "orange"]

let text = "one  two   three"
let words = text.split()                // ["one", "two", "three"] (по пробелам)

let data = "a:b:c:d"
let parts = data.split(":", 2)          // ["a", "b:c:d"] (максимум 2 части)
```

Части — новые строки. Между двумя разделителями подряд, перед первым и после последнего стоит пустая строка:

```efen
",a,".split(",")                        // ["", "a", ""]
"".split(",")                           // [""]
"  ".split()                            // []: без аргумента пустых частей нет
```

Разделитель не бывает пустым, `limit` не меньше 1; последняя часть хранит оставшиеся разделители.

### Объединение

```efen
let words = ["Hello", "World"]
let result = words.join(" ")            // "Hello World"

let numbers = [1, 2, 3]
let csv = numbers.join(", ")            // "1, 2, 3"
```

`join` есть у массива элементов любого типа с `Interpolatable`; у пустого массива он даёт пустую строку.

### Повторение

```efen
let dash = "-"
let line = dash.repeating(10)              // "----------"

let pattern = "ab"
let result = pattern.repeating(3)          // "ababab"
```

<a id="padding-дополнение"></a>

### Дополнение до заданной длины

```efen
let num = "42"

num.padStart(5, "0")                    // "00042"
num.padEnd(5, "0")                      // "42000"

let word = "Hi"
word.padStart(10)                       // "        Hi" (пробелами)
```

Ширина считается в символах, как `length()`. Заполнитель из нескольких символов повторяется и обрезается по ширине;
пустым он не бывает. Строка, которая не короче ширины, возвращается без изменений, новой строкой.

## Число в строке

Текст собирает интерполяция, ширину дают [`padStart` и `padEnd`](#padding-дополнение). Число цифр после точки и
систему счисления задаёт метод числа из [`std::text`](../std/text.md):

```efen
use std::text

let pi = 3.14159
"Pi: ${pi.fixed(digits: 2)}"             // "Pi: 3.14"
"Pi: ${pi.fixed(digits: 4)}"             // "Pi: 3.1416"
"0x${255.toString(radix: 16)}"           // "0xff"

let price = 7.5
"${price.fixed(digits: 2).padStart(8)}"  // "    7.50"
"${"left".padEnd(10)}|"                  // "left      |"
```

Отдельного языка форматов в строке нет: функции `String.format` нет.

## Вывод текста

Текст в стандартный вывод пишут две функции std. `print` заканчивает строку, `write` оставляет её открытой:

```efen
write("Имя: ")                           // вывод продолжится на этой же строке
print("Анна")                            // строка закончена
print("готово")
// Имя: Анна
// готово
```

Целая строка нужна чаще, поэтому у неё короткое привычное имя. `write` берут для приглашения ко вводу и для хода
работы, который дописывают в одну строку. Функции `println` нет.

## Сравнение строк

### Операторы сравнения

```efen
let a = "apple"
let b = "banana"

a == b                                   // false
a != b                                   // true
a < b                                    // true (лексикографически)
a > b                                    // false
```

### Методы сравнения

```efen
let a = "Apple"
let b = "apple"

a.equals(b)                              // false
a.equalsIgnoreCase(b)                    // true

a.compareTo(b)                           // < 0 (a меньше b)
b.compareTo(a)                           // > 0 (b больше a)
```

## Работа с Unicode

### Графемные кластеры

```efen
use std::text

let emoji = "👨‍👩‍👧‍👦"
emoji.length()                           // 7 кодовых точек Unicode
emoji.graphemeLength()                   // 1 графемный кластер

let text = "café"
text.length()                            // 4
text.graphemeLength()                    // 4
```

`length()` считает кодовые точки Unicode, `graphemeLength()` — графемные
кластеры. Число байтов UTF-8 возвращает отдельная операция `byteLength()`. `graphemeLength()`, `graphemes()` и
`normalize()` даёт [`std::text`](../std/text.md): им нужны таблицы Unicode, и программа без них таблиц не несёт.

<a id="позиция-в-строке"></a>

### Позиция в строке

Позиция в строке — номер символа, а не байта (решение Edmond 2026-12-25). Символ здесь — кодовая точка, та же
единица, которую считает `length()`: первая позиция `0`, позиция за последним символом равна `length()`. Так считают
все операции, которые берут или возвращают позицию: `indexOf`, `lastIndexOf`, `substring`, `slice`, срезы `text[a..<b]`:

```efen
let text = "жук!"

text.length()                 // 4
text.byteLength()             // 7: русская буква занимает 2 байта
text.indexOf("!")             // 3
text[0..<3]                   // "жук"
```

Поэтому срез не разрезает символ. Место символа в памяти находят проходом по байтам строки.

### Итерация по символам

```efen
use std::text                            // для graphemes()

let text = "Hello"

// Обход кодовых точек Unicode
for ch in text.chars() {
    print(ch)
}

// Итерация по графемным кластерам
for grapheme in text.graphemes() {
    print(grapheme)
}
```

### Нормализация Unicode

```efen
use std::text

let text1 = "café"                       // é как один символ
let text2 = "cafe\u{0301}"               // e и отдельный комбинируемый знак ударения

text1 == text2                           // false

text1.normalize() == text2.normalize()   // true
```

`normalize()` даёт форму NFC. Остальные формы и правила — в [`std::text`](../std/text.md#нормализация).

## Регулярные выражения

<a id="создание-regex"></a>

### Создание регулярного выражения

```efen
let pattern = Regex(r"\d+")
let email = Regex(r"^[a-z0-9]+@[a-z]+\.[a-z]{2,}$")
```

### Поиск совпадений

```efen
let text = "The year is 2024"
let pattern = Regex(r"\d+")

if pattern.isMatch(text) {
    print("Found numbers!")
}

let matches = pattern.findAll(text)      // ["2024"]
```

<a id="замена-с-помощью-regex"></a>

### Замена по регулярному выражению

```efen
let text = "Phone: 123-456-7890"
let pattern = Regex(r"\d")

text.replaceRegex(pattern, "X")          // "Phone: XXX-XXX-XXXX"
```

### Группы захвата

```efen
let pattern = Regex(r"(\d{4})-(\d{2})-(\d{2})")
let date = "2024-03-15"

if let captures = pattern.captures(date) {
    let year = captures[1]               // "2024"
    let month = captures[2]              // "03"
    let day = captures[3]                // "15"
}
```

## Кодировки

### UTF-8 (по умолчанию)

```efen
let text = "Привет"
let bytes = text.toBytes()               // UTF-8 bytes
let restored = String.fromBytes(bytes)  // "Привет"
```

### Другие кодировки

```efen
use std::text

let text = "Привет"

let bytes = text.encode(.windows1251)    // 6 байтов
String.decode(bytes, .windows1251)       // "Привет"
text.encode(.utf16LittleEndian)          // 12 байтов
text.encode(.ascii)                      // бросает UnencodableCharacter: буквы 'П' в ASCII нет
```

Кодировку называет значение перечисления `TextEncoding`, а не строка: опечатку видит компилятор. Список кодировок и
ошибки — в [`std::text`](../std/text.md#кодировки).

<a id="новая-строка-или-та-же"></a>

## Преобразование строки и изменение на месте

Методы преобразования, например `toUpperCase()`, возвращают новую строку.
Исходная строка сохраняется:

```efen
let text = "Hello"

// Это создаёт НОВУЮ строку
let upper = text.toUpperCase()

// text остаётся неизменным
print(text)                               // "Hello"
print(upper)                              // "HELLO"
```

Менять строку на месте могут только `mut`-методы, и только у `var`:

```efen
var text = "Hello"
text.append(" World")                     // "Hello World"
text.insert(5, ",")                       // "Hello, World"
```

## Производительность

### Дописывайте в цикле, а не пересоздавайте

```efen
// Плохо - каждый шаг создаёт новую строку
var result = ""
for i in 1..1000 {
    result = "${result}${i}"
}

// Хорошо - дописывает в ту же строку
var result = ""
for i in 1..1000 {
    result.append("${i}")
}
```

<a id="используйте-срезы-вместо-substring"></a>

### Используйте срезы для подстрок

```efen
// Хорошо - срез не копирует данные
let slice = &text[0..<5]

// Может быть менее эффективно
let sub = text.substring(0, 5)
```

## Лучшие практики

1. **Собирайте строку интерполяцией**
   ```efen
   let msg = "Hello, ${name}!"
   ```

2. **Для путей и регулярных выражений используйте строки без обработки управляющих последовательностей**
   ```efen
   let path = r"C:\Users\Name"
   let pattern = r"\d+\.\d+"
   ```

3. **Проверяйте пустоту правильно**
   ```efen
   // Проверка на пустую строку
   if text.isEmpty() { }

   // Проверка на пустую строку или только пробелы
   if text.isBlank() { }
   ```

4. **Используйте многострочные строки для читаемости**
   ```efen
   let query = """
       SELECT name, email
       FROM users
       WHERE active = true
       """
   ```

5. **Дописывайте в одну строку через `append`**
   ```efen
   var text = ""
   text.append("Line 1\n")
   text.append("Line 2\n")
   text.append("Line 3\n")
   ```

## Особенности

1. Строки в Efen используют UTF-8 по умолчанию. После последнего байта в буфере всегда лежит 0, в длину он не
   входит: `name.cString` отдаёт строку в C без копии. У среза строки нуля нет, `cString` среза копирует
2. Строку меняют только `mut`-методы и только у `var`; оператора `+` у строк нет
3. Интерполяция вычисляется во время выполнения
4. Срезы строк предоставляют доступ к исходным данным без копирования
5. Поддержка полного набора Unicode, включая emoji и сложные графемы
