# `std::text`: числа в тексте, видимые символы, нормализация, кодировки

[Документация](../README.md) · [Строки](../types/strings.md) · [Вещественные числа](../types/constants.md#вещественные-числа) · [Математика](math.md)

```efen
use std::text

print("Pi: ${pi.fixed(digits: 2)}")                // Pi: 3.14
print("0x${color.toString(radix: 16)}")            // 0xff8800
print("👨‍👩‍👧‍👦!".graphemeLength())                      // 2
if typed.normalize() == saved.normalize() { … }    // é одним символом и é из двух
let bytes = "Привет".encode(.windows1251)          // 6 байтов
```

Модуль добавляет методы к `String`, `StringSlice`, `Float`, целым типам и `Byte`: эти типы
[разрешают чужие стратегии](../strategies.md#право-применить-стратегию). Методы видны после строки `use std::text`. Всё
остальное у строки — длина, поиск, срезы, регистр, ширина — даёт язык, без `use` ([строки](../types/strings.md)).

Каждый метод, который даёт `String` или `[Byte]`, создаёт новое значение. `graphemes()` ничего не копирует.

## Число с заданным числом цифр после точки

```efen
fn fixed(digits: Int) -> String             // у Float
    requires digits >= 0

let pi = 3.14159
"${pi.fixed(digits: 2)}"                    // 3.14
"${pi.fixed(digits: 4)}"                    // 3.1416
"${pi.fixed(digits: 0)}"                    // 3: без точки
pi.fixed(digits: 2).padStart(8)             // "    3.14"
```

Цифры точные: берётся настоящее двоичное значение числа и округляется один раз. Поэтому на каждой платформе цифры
одни и те же. Середина между двумя ответами округляется к чётной последней цифре, как в IEEE 754, C, Rust, Go и Python.

| Вызов | Результат |
|---|---|
| `1.005.fixed(digits: 2)` | `1.00`: в памяти лежит 1.00499999999999989… |
| `0.125.fixed(digits: 2)`, `0.375.fixed(digits: 2)` | `0.12`, `0.38`: ровно середина, последняя цифра чётная |
| `2.5.fixed(digits: 0)` | `2`; `round(2.5)` из [`std::math`](math.md) даёт `3.0`: там половина идёт от нуля |
| `(-0.001).fixed(digits: 2)` | `-0.00`: знак числа сохраняется |
| `1e21.fixed(digits: 1)` | `1000000000000000000000.0`: порядок не пишется никогда |
| `0.1.fixed(digits: 20)` | `0.10000000000000000555`: сколько цифр ни попросить, они настоящие |
| NaN, бесконечности | `nan`, `inf`, `-inf`, как у [`"${x}"`](../types/constants.md#текст-числа) |

Отрицательное `digits` — нарушенное условие, как и `radix` вне 2…36 ниже: ошибка компиляции, если число известно, иначе
остановка программы ([условия](../conditions.md)). Верхней границы у `digits` нет.

У `Float32` метода нет: `Float(x).fixed(digits: 2)`, преобразование точное.

## Целое в другой системе счисления

```efen
fn toString(radix: Int) -> String                          // у каждого целого типа и у Byte
    requires radix >= 2 && radix <= 36

fn parseInt(string: String, radix: Int = 10) -> Int?
    requires radix >= 2 && radix <= 36
fn parseUInt(string: String, radix: Int = 10) -> UInt?     // то же для чисел больше Int.max

255.toString(radix: 16)                     // "ff"
5.toString(radix: 2)                        // "101"
"0x${10.toString(radix: 16).padStart(2, "0").toUpperCase()}"   // "0x0A"

parseInt("ff", radix: 16)                   // 255
parseInt("101", radix: 2)                   // 5
parseInt("xyz", radix: 16)                  // null
```

- В файле с `use std::text` имя `parseInt` значит эту функцию; без него — [`parseInt`](../types/optional.md#из-функций)
  прелюдии, у которой основания нет. С одним аргументом обе читают одинаково. Функцию с двумя параметрами `map` именем не
  берёт, поэтому здесь пишут `texts.map => parseInt(item)`, а `texts.map(parseInt)` собирается только без `use std::text`.
- Буквы строчные, приставки `0x` и `0b` нет: её, ширину и заглавные буквы пишет программа.
- Отрицательное число пишется со знаком: `(-255).toString(radix: 16) == "-ff"`. `parseInt` читает этот текст обратно.
- `parseInt` понимает и `ff`, и `FF`, а `0xff`, `f_f` и ` ff` — нет, `null`. Число, которое не помещается в `Int`, тоже
  `null`. У `parseUInt` `null` даёт и знак минус.

## Видимые символы (графемные кластеры)

```efen
fn graphemeLength -> Int                    // у String и StringSlice
fn graphemes -> …                           // обход: каждый символ — &read StringSlice

let name = "Zoe\u{301} 👍🏽"
name.length()                               // 7 кодовых точек
name.graphemeLength()                       // 5
for symbol in name.graphemes() { print(symbol) }   // Z, o, é, пробел, 👍🏽
```

Видимый символ — расширенный графемный кластер по правилам Unicode (UAX #29), без настроек языка. `symbol` — срез той же
строки: пока он используется, строку нельзя изменить; `copy symbol` даёт `String`. Перевод строки `\r\n` — один символ.
У пустой строки символов нет.

Позиции в строке по-прежнему считают кодовые точки ([позиция в строке](../types/strings.md#позиция-в-строке)). Доступа к
видимому символу по номеру нет: его место ищут проходом, и `graphemes()` показывает этот проход.

## Нормализация

```efen
enum NormalizationForm {
    nfc                                     // составные символы: é — один
    nfd                                     // разложенные: e и знак ударения
    nfkc                                    // то же, но ещё и «ﬁ» → «fi», «①» → «1»
    nfkd
}

fn normalize -> String                      // NFC; у String и StringSlice
fn normalize(form: NormalizationForm) -> String

"cafe\u{301}".normalize() == "café"         // true
"ﬁle".normalize(form: .nfkc)                // "file"
```

Правила — UAX #15. NFC не меняет вид текста, её берут для сравнения и хранения. NFKC и NFKD теряют различия, их берут для
поиска. `==` сам ничего не нормализует. Символ, которого в таблицах нет, остаётся как есть.

## Кодировки

```efen
enum TextEncoding {
    utf8
    utf16LittleEndian
    utf16BigEndian
    ascii
    latin1                                  // ISO 8859-1
    windows1251
    windows1252
}

fn encode(encoding: TextEncoding) -> [Byte] throws UnencodableCharacter   // у String и StringSlice
static fn decode(bytes: read Slice<Byte>, encoding: TextEncoding) -> String throws EncodingError

class UnencodableCharacter: Exception {
    let character: Char
    let at: Int                             // позиция символа в строке
    let encoding: TextEncoding
}

let bytes = "Привет".encode(.windows1251)
String.decode(bytes, .windows1251)          // "Привет"
"Привет".encode(.ascii)                     // бросает: character 'П' at 0 has no code in ascii
String.decode([0xC8, 0x80], .ascii)         // бросает EncodingError с at == 0
```

- Символ, которого нет в кодировке, бросает `UnencodableCharacter`; сам он ничем не заменяется.
- Байты, которые не текст в этой кодировке, бросают `EncodingError`, как `String.fromBytes`. `at` — номер байта, с которого
  начинается первый неверный символ: половина пары UTF-16, последний байт нечётного текста UTF-16, байт от `0x80` в
  ASCII, байт без символа в таблице Unicode (`0x98` в Windows-1251; `0x81`, `0x8D`, `0x8F`, `0x90`, `0x9D` в
  Windows-1252).
- Метки порядка байтов `encode` не пишет, а `decode` не убирает и порядок по ней не выбирает: метка остаётся первым
  символом, `\u{FEFF}`.
- Для UTF-8 короче `toBytes()` и `String.fromBytes(bytes)`; `.utf8` нужен, когда кодировку выбирают при выполнении.

## Версия Unicode и размер таблиц

Таблицы сделаны из файлов Unicode 18.0.0, той же версии, что у регистра букв. Программа несёт только таблицы того, что
вызывает; строка `use` их не добавляет.

| Что вызвано | Таблицы, около |
|---|---|
| `graphemes()`, `graphemeLength()` | 6 КБ |
| `normalize()` | 40 КБ |
| `normalize(form:)` | 90 КБ |
| `encode`, `decode` | меньше 1 КБ |
| `fixed`, `toString(radix:)`, `parseInt` | новых таблиц нет |

## Чего нет в первой версии

Запись числа с порядком (`1.50e+10`), разделители тысяч, `fixed` с округлением на выбор; деление на слова и предложения;
замена неверных байтов и недостающих символов вместо исключения; остальные кодировки (KOI8-R, Shift_JIS, GBK) — их даёт
пакет.
