# `std::json`: JSON

[Документация](../README.md) · [Base64](base64.md) · [Размеченные объединения](../types/variant.md) · [Словари](../types/dictionaries.md)

JSON читают и пишут по RFC 8259, без расширений: ни комментариев, ни запятой после последнего элемента.

```efen
use std::json

let config = Json.parse(readFile("config.json"))
let port = config["server"]?["port"]?.int() ?? 8080

if let users = config["users"]?.array() {
    for user in users { print(user["name"]?.string() ?? "без имени") }
}

print("${config}")                               // в одну строку, без пробелов
writeFile("copy.json", "${config.indented(2)}")  // с отступом в два пробела
```

## `Json`: значение

```efen
alias JsonObject = OrderedDictionary<String, Json>

variant Json {
    conforms Copyable, Equatable, Interpolatable

    nullValue
    bool { let value: Bool }
    number { let value: JsonNumber }
    string { let value: String }
    array { let items: [+Json] }
    object { let members: JsonObject }
}
```

Шесть случаев — шесть видов значений JSON. Случай `null` назван `nullValue`: `null` — слово языка. Имена объекта идут
в том порядке, в котором стояли в тексте.

```efen
static fn parse(text: read StringSlice) -> own Json throws JsonSyntaxError

read fn indented(spaces: Int) -> IndentedJson    // текст с отступами, для "${…}"

// Значение этого вида или null, если вид другой.
read fn bool -> Bool?
read fn int -> Int?
read fn float -> Float?
read fn string -> &read<self[_]> String?
read fn array -> &read<self[_]> [+Json]?
read fn object -> &read<self[_]> JsonObject?
read fn isNull -> Bool

json["name"]                                     // &read Json?: null, если имени нет или json не объект
```

- Строка, массив, объект и `json["name"]` — ссылки внутрь `json`, копии нет. Своё значение даёт `copy`.
- `null` в тексте — значение: `json["name"]` даёт для него `Json.nullValue`, а для имени, которого нет, — `null` языка.
- `==` не смотрит на порядок имён объекта, порядок в массиве важен.

Новое значение собирают из частей:

```efen
static fn of(value: Bool) -> own Json            // и Int, Float, own String
static fn of<T: ToJson & Movable>(items: read [+T]) -> own Json   // массив

var members = JsonObject()
members["name"] = Json.of("Аня")
members["age"] = Json.of(30)
members["boss"] = Json.nullValue
let user = Json.object(members: take members)
print("${user}")                                 // {"name":"Аня","age":30,"boss":null}
```

### `JsonNumber`: число

У JSON один вид числа, у Efen их два. Поэтому число помнит, каким оно написано:

```efen
struct JsonNumber {
    conforms Copyable, Equatable, Interpolatable
}

JsonNumber(5)                                    // из Int
JsonNumber(1.5)                                  // из Float; JsonWriteError для NaN и бесконечности
read fn int -> Int?
read fn float -> Float?
```

| В тексте | `int()` | `float()` | Записывается |
|---|---|---|---|
| `42` | `42` | `42.0` | `42` |
| `1.5`, `1e2` | `null` | `1.5`, `100.0` | `1.5`, `100.0` |
| `1.0` | `null` | `1.0` | `1.0` |
| `-0` | `null` | `-0.0` | `-0.0` |
| `12345678901234567890`, больше `Int` | `null` | ближайший `Float` | как в тексте |
| `1e400`, больше `Float` | `null` | `null` | как в тексте |
| `1e-999`, меньше самого малого `Float` | `null` | `0.0` | как в тексте |

- `int()` не округляет и не отбрасывает дробь: число с точкой или степенью — не `Int`, даже `1.0`.
- Дробь становится ближайшим `Float`, как литерал языка: `0.1` и `0.1000000000000000055` — одно число.
- `==` сравнивает числа одного вида: `1` и `1.0` не равны.
- Число, которое не держит ни `Int`, ни `Float`, хранится своим текстом: чтение от него не падает,
  и запись его не портит.

## Свой тип

Как тип становится JSON и читается из него, пишет его автор:

```efen
contract ToJson {
    read fn toJson -> own Json
}

contract FromJson {
    static fn fromJson(json: read Json) -> own Self?   // null: этот JSON — не такое значение
}
```

```efen
struct User {
    let name: String
    let age: Int
}

strategy UserJson for User {
    conforms ToJson, FromJson

    read fn toJson -> own Json {
        var members = JsonObject()
        members["name"] = Json.of(copy self.name)
        members["age"] = Json.of(self.age)
        return Json.object(members: take members)
    }

    static fn fromJson(json: read Json) -> own User? {
        guard let name = json["name"]?.string() else { return null }
        guard let age = json["age"]?.int() else { return null }
        return User(name: copy name, age: age)
    }
}

let user = User.fromJson(Json.parse(text))       // User?
let users = Json.parse(list).list<User>()        // [+User]?
```

`json.list<T>()` даёт `null`, если `json` не массив или хоть один элемент — не `T`. Лишнее имя в объекте — не ошибка,
если автор его не проверил. Автор, которому нужна причина отказа, бросает в `fromJson` своё исключение.

## По частям: `JsonReader` и `JsonWriter`

Файл, который не помещается в память, читают и пишут без дерева: программа берёт следующую часть или пишет её.
`Json.parse` и `"${json}"` работают по тем же правилам.

```efen
variant JsonPiece {
    beginObject
    endObject
    beginArray
    endArray
    name { let text: String }                    // имя в объекте; за ним идёт его значение
    string { let value: String }
    number { let value: JsonNumber }
    bool { let value: Bool }
    nullValue
}

struct JsonReader { … }                          // над любым ByteSource, который остаётся у программы

JsonReader(from: file)
mut fn next -> own JsonPiece? throws JsonSyntaxError   // null: значение кончилось, и за ним ничего нет
mut fn value -> own Json? throws JsonSyntaxError       // следующее значение целиком; null: дальше не значение

struct JsonWriter { … }                          // над любым ByteSink, который остаётся у программы

JsonWriter(to: file, indent: 2)                  // indent: 0, по умолчанию, — в одну строку
mut fn beginObject
mut fn endObject
mut fn beginArray
mut fn endArray
mut fn name(text: read StringSlice)
mut fn write(value: read Json)                   // и Bool, Int, Float, read StringSlice
mut fn finish                                    // JsonWriteError, если значение не дописано
```

```efen
let file = File.open("events.json")              // [{"kind": "login", …}, …]
var reader = JsonReader(from: file)
var logins = 0
if reader.next()! is .beginArray {             // пустой файл — уже JsonSyntaxError
    while let event = reader.value() {           // в памяти одно событие
        if event["kind"]?.string() == "login" { logins += 1 }
    }
}
```

```efen
let file = FileWriter.create("squares.json")
defer (take file).close()
var writer = JsonWriter(to: file)
writer.beginArray()
for i in 0..<1_000_000 { writer.write(i * i) }
writer.endArray()
writer.finish()
```

- Там, где `value()` даёт `null`, — конец массива, конец объекта или имя, — часть не пропущена: её даст `next()`.
- Запятые и отступы ставит `JsonWriter`. Порядок частей проверяет он же: значение в объекте без имени, `endArray`
  вместо `endObject`, второе значение после первого — `JsonWriteError`.
- `next()` отдаёт части до того, как прочитан остаток файла, поэтому ошибка в его конце приходит после них.

## Ошибки

```efen
class JsonSyntaxError: Exception {
    let line: Int                                // с 1
    let column: Int                              // с 1, в символах
    let expected: String
}

class JsonWriteError: Exception {
    let problem: String
}
```

Текст ошибки: `line 3, column 14: expected ',' or '}'`. Ошибки самого файла (`IOError`) проходят как есть.

## Края

| Что | Что будет |
|---|---|
| пустой текст, `{"a":1,}`, `[01]`, `'a'`, `NaN`, комментарий, метка UTF-8 (BOM) в начале | `JsonSyntaxError` |
| после значения есть что-то, кроме пробелов: `1 2`, `{} x` | `JsonSyntaxError`; файл с JSON в каждой строке читают через `readLines` |
| имя повторяется: `{"a": 1, "a": 2}` | остаётся последнее значение на месте первого имени, как в JavaScript, Python и Rust; `JsonReader` отдаёт оба |
| массивы и объекты вложены глубже 512 | `JsonSyntaxError` при чтении, `JsonWriteError` при записи; стек не кончается |
| `"\uD83D\uDE00"`: пара половин UTF-16 | один символ, `😀` |
| `"\uD800"`: половина без пары | `JsonSyntaxError`: такого символа нет, и строка Efen его не держит |
| байты из `ByteSource` — не UTF-8 | `JsonSyntaxError` на этом байте |
| `Json.of(Float.NAN)`, `JsonNumber(Float.INFINITY)`, `writer.write(Float.NAN)` | `JsonWriteError`: в JSON такого числа нет, и `null` вместо него не пишется |

При записи экранируются `"`, `\` и управляющие символы до U+001F, остальное идёт как есть, в UTF-8. `Float`
записывается кратчайшим текстом, который читается обратно в те же биты.

### Набор JSONTestSuite

Все `y_` принимаются, все `n_` отклоняются. Случаи `i_`, где RFC оставляет выбор:

| Случаи | Решение |
|---|---|
| `i_number_*`: число больше `Int` или `Float` либо слишком близко к нулю | принимаются, текст числа хранится |
| `i_structure_500_nested_arrays` | принимается: предел 512 |
| `i_string_*` и `i_object_key_*` с половиной пары UTF-16 | отклоняются |
| `i_string_*` не в UTF-8, в том числе UTF-16 | отклоняются |
| `i_structure_UTF-8_BOM_empty_object` | отклоняется |

## Чего нет в первой версии

Построение JSON из полей типа без кода автора, комментарии и другие расширения, поиск по пути (JSON Pointer), схемы.
