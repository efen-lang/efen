<a id="optional-types-опциональные-типы"></a>

# Опциональные типы: `T?`

Опциональный тип `T?` позволяет хранить значение типа `T` или обозначить
его отсутствие через `null`. Возможность отсутствия видна в типе, поэтому
код должен её учитывать при обращении к значению.

<a id="что-такое-optional"></a>

## Значение или его отсутствие

Например, `Int?` может содержать целое число или `null`.

`null` означает отсутствие значения. Это не число `0` и не нулевой указатель.
У него нет единого для всех типов представления в памяти: способ хранения
задаётся в типе. Например, отсутствие может храниться как специальное число,
как нулевой указатель или как отдельный признак. В коде Efen во всех этих
случаях пишется `null`; подробности хранения не меняют его смысла.

```efen
var optionalInt: Int? = 42        // Содержит значение
var emptyOptional: Int? = null    // Отсутствие значения
```

### Синтаксис

Для объявления опционального типа используется символ `?` после имени типа:

```efen
let name: String?           // строка или null
let age: Int?               // целое или null
let values: [Int]?          // массив целых или null
let callback: ((Int) -> Void)?  // функция или null
```

Каноническая запись опционального типа — `T?`: встроенная короткая запись компилятора для типа рантайма
`Optional<T>`. Псевдонимом (`alias`) её не объявить. Полное имя `Optional<T>` пишется только для вложенного
опционального типа; `Optional<Int>` вместо `Int?` и `T | null` получают диагностику стиля. Значения записываются
только `null` и самим значением:

```efen
let number: Int? = 42
let absent: Int? = null
```

Право перед `T?` относится к значению внутри: `edit T?` — это `Optional<edit T>`, `read T?` — `Optional<read T>`,
`&edit T?` — `Optional<&edit T>`. Это сахар: компилятор раскрывает его при переводе в HIR, и FLOW видит обычный
обобщённый тип. Поле значения у `T?` без права владеет им, поэтому `let x: Name? = n` с некопируемым `n` — ошибка:
пишут `take n` или `copy n`. У `T?` с правом поле заимствует, поэтому `show(o: n)` при `o: read Name?` передаёт
заимствование `n` во временное опциональное значение, а `o!` внутри функции имеет тип `read Name` и целиком не
пишется.

```efen
fn reshape(o: edit Shape?) {            // Optional<edit Shape>
    o!.name = "b"                       // запись поля через edit-член unwrap
    o! = Shape.square(side: 1)          // ошибка: edit не переписывает заимствованное значение целиком
}
var n = Shape.circle(name: "a")
reshape(o: n)                           // поле временного Optional заимствует n
```

Вложенный опциональный тип сохраняет каждый уровень отсутствия значения:

```efen
Optional<Optional<String>>
Optional<String?>
```

Обе записи различают отсутствие внешнего уровня и присутствующий внешний уровень
с `null` внутри. Повторение постфиксного оператора не является синтаксисом типа:
`String??` — ошибка; вложенность записывается через `Optional<Optional<String>>`. Значение
вложенного уровня задаётся через тип:

```efen
let inner: String? = null
let outer: Optional<String?> = inner      // внешний уровень есть, внутри null
let empty: Optional<String?> = null       // внешнего уровня нет
```

<a id="зачем-нужны-optional"></a>
<a id="проблема-null-в-других-языках"></a>

## Зачем явно указывать отсутствие значения

Если поиск может не дать результата, это должно быть видно в типе результата.
Например, `findUser(id: Int) -> User?` сообщает вызывающему коду, что пользователь
может отсутствовать. До обращения к его полям нужно проверить результат.

<a id="решение-через-optional"></a>

### Проверка опционального значения

```efen
// Efen: тип явно показывает возможность отсутствия значения
fn findUser(id: Int) -> User? {
    // Явно возвращаем optional
    return null  // OK, соответствует типу User?
}

let user = findUser(id: 123)
// user имеет тип User?, компилятор заставит проверить
print(user.name)  // ❌ ОШИБКА КОМПИЛЯЦИИ!
```

<a id="создание-optional-значений"></a>

## Создание опциональных значений

### Из обычного значения

```efen
let number: Int? = 42
let text: String? = "Hello"
```

### Явное отсутствие значения

```efen
let empty: String? = null
```

### Автоматическое преобразование

```efen
let value: Int = 42
let optional: Int? = value  // Значение присутствует; дополнительный объект не подразумевается
```

### Из функций

```efen
fn parseInt(string: String) -> Int? {
    // Возвращает Int? если парсинг успешен, иначе null
    if let result = tryParse(string) {
        return result
    }
    return null
}

let number = parseInt("42")    // Int?
let invalid = parseInt("abc")  // Int? = null
```

<a id="работа-с-optional-значениями"></a>

## Проверка и извлечение значений

<a id="1-optional-binding-if-let"></a>

### 1. Проверка и извлечение значения (if let)

`if let` проверяет наличие значения и связывает его с именем внутри ветки.
При `null` выполняется ветка `else`, если она есть:

```efen
let optionalName: String? = "Иван"

if let name = optionalName {
    print("Привет, ${name}!")  // name имеет тип String
} else {
    print("Имя не указано")
}
```

Одновременная проверка нескольких значений:

```efen
let optionalName: String? = "Иван"
let optionalAge: Int? = 25

if let name = optionalName, let age = optionalAge {
    print("${name}, возраст: ${age}")
} else {
    print("Недостаточно данных")
}
```

С дополнительными условиями:

```efen
if let age = optionalAge, age >= 18 {
    print("Совершеннолетний: ${age} лет")
}
```

Опциональную ссылку разворачивают тем же `if let` с `&`: в ветке `p` — ссылка, и запись в неё пишет место. `?` в
конце ссылочного типа относится к ссылке; ссылку на слот опционального типа пишут в скобках. Исключение — `&out`:
`p: &out T?` — ссылка на слот типа `T?`, который функция записывает на каждом возврате, при отказе `null`
([выходной слот](ownership.md#владение-которое-функция-забирает-не-всегда)):

```efen
fn bump(x: &edit Int32?) { if let p = &x { p += 1 } }   // x — ссылка или null
fn clear(x: &edit (Int?)) { x = null }                  // ссылка на слот типа Int?
```

<a id="2-guard-let-ранний-выход"></a>

### 2. Ранний выход: `guard let`

Для функций с ранним выходом:

```efen
fn greet(name: String?) {
    guard let given = name else {
        print("Имя не указано")
        return
    }

    // given доступен во всей оставшейся функции
    print("Привет, ${given}!")
}
```

Привязка не берёт имя параметра: `guard let name = name` и `if let name = name` у параметра `name` — ошибки
([параметры](ownership.md#параметры)).

<a id="3-nil-coalescing-operator-"></a>

### 3. Значение по умолчанию: `??`

Предоставляет значение по умолчанию:

```efen
let optionalName: String? = null
let name = optionalName ?? "Гость"
print(name)  // "Гость"
```

С вычисляемым значением:

```efen
let name = optionalName ?? getDefaultName()
```

Цепочка операторов:

```efen
let result = option1 ?? option2 ?? option3 ?? "default"
```

<a id="4-optional-chaining"></a>

### 4. Цепочка обращений с проверкой `null`

Безопасный доступ к свойствам и методам:

```efen
class Person {
    var name: String
    var address: Address?
}

class Address {
    var street: String
    var city: String
}

let person: Person? = getPerson()

// Без optional chaining
if let person = person {
    if let address = person.address {
        print(address.city)
    }
}

// С optional chaining
print(person?.address?.city)  // Вернет String? или null
```

Вызов методов в цепочке с проверкой наличия значения:

```efen
class Calculator {
    fn add(a: Int, b: Int) -> Int {
        return a + b
    }
}

let calc: Calculator? = Calculator()
let result = calc?.add(a: 5, b: 3)  // Int?
```

#### Присваивание через цепочку

Инструкция `a?.b = v` записывает `v` в `a!.b`, если `a != null`, и ничего не делает, если `a == null`.
`a` вычисляется один раз. Правая часть вычисляется только при `a != null`: при `a == null` её вызовы не выполняются
и `take` в ней ничего не забирает. Цепочка допустима: `a?.b?.c = v` пишет, только если `a` и `a.b` не равны `null`.
Составное присваивание устроено так же: `a?.count += 1` значит `a!.count += 1` при `a != null`. Как и `=`, это
инструкция: значения у неё нет. Запись `a?[i] = v` подчиняется тому же правилу:
она записывает `v` в `a![i]` при `a != null`, а индекс и правая часть вычисляются только в этом случае.

Инструкция равна `if let t = a { t.b = v }`: цепочка до последнего `?` вычисляется первой и один раз, а внутри ветки
действует общий [порядок присваивания](../operators.md#порядок-вычисления-присваивания): сначала правая часть, затем
остаток места (индекс в `a?[i]`), затем запись. `t` связан как в `if let`: правая часть, которая меняет структуру `a`
или отдаёт вызову запись `a` целиком, вызывает ошибку по правилам псевдонима.

Запись требует того же права, что и `a!.b = v`, по общим правилам записи поля
([права](ownership.md#права-владения-и-доступа), [области доступа](access-regions.md#права)).
`take` справа передаёт владение только на пути, где запись выполнена. На пути `a == null` источник сохраняет
значение: опциональное поле не получает `null`, а локальная переменная после инструкции владеет значением только на
этом пути. Для такой переменной действует правило 4 [связывания](ownership.md#связывание-существующего-значения): в
конце области значение уничтожается на этом пути, а `take` и `return` с этой переменной после инструкции вызывают ошибку.

Значение, которое неявно не уничтожается, справа так не передают: `take` значения, тип которого не соответствует
`ImplicitlyDestroyable` ([`ImplicitlyDestroyable`](../disposable.md#implicitlydestroyable)), и `tie` якоря
([ничего не теряется](../memory/layout/lifetime.md#74-ничего-не-теряется), локальный владелец, правило 2). На пути
`a == null` такое значение остаётся у переменной, израсходовать его после инструкции нельзя, и компилятор выдаёт
ошибку на выходе. Такую запись пишут через `if let` с веткой `else`, которая расходует значение.

```efen
list.head?.prev = node           // список пуст: ничего не записано
cache?.hits += 1
slot?.job = take pending         // slot == null: pending сохраняет задачу
```

<a id="5-forced-unwrapping-"></a>

### 5. Явное извлечение: `!`

`x!` разворачивает `T?` в `T`. Если значение `null`, бросается
`MissingOptionalError`; исключение входит в выведенный `throws` функции, как и
у контекстного извлечения. Таким образом, `!` явно выбирает поведение
при отсутствии значения: возникает `MissingOptionalError`.

`x!` — вызов `unwrap`, `x != null` — вызов `hasValue`, `if let` — `hasValue`, затем `unwrap`. Контракты этих
операций объявлены в `lang::`, тип `Optional<T>` и его стратегии даёт рантайм
([роли рантайма](../runtime/lang-roles.md#где-что-лежит)):

```efen
read fn hasValue -> Bool nothrows
Access<self.value> fn unwrap -> &Access<self.value> T throws only MissingOptionalError
    ensures throws MissingOptionalError <==> !hasValue()
```

После `x != null` вызов `x!` по `ensures` не бросает. Право `unwrap` — параметр: член выбирает позиция `x!`, не
шире права на значение внутри `x`, как у `v[i]` ([контракты операторов](../runtime/lang-roles.md#контракты-операторов)).
Чтение берёт `read`; запись поля (`o!.name = "b"` при `o: edit Shape?`) — член `edit`, и это запись в значение
внутри `o`.

```efen
let optionalNumber: Int? = 42
let number = optionalNumber!  // Int = 42

let empty: Int? = null
let value = empty!            // бросает MissingOptionalError
```

Используйте `!`, когда отсутствие значения должно приводить к ошибке.
Если отсутствие — ожидаемый результат, обработайте его через `if let`,
`guard let`, `??` или `match`.

```efen
if optionalValue != null {
    let value = optionalValue!  // Безопасно после проверки
    // Но лучше использовать if let!
}
```

### 6. Проверка на `null`

Явная проверка:

```efen
if optionalValue != null {
    // Значение присутствует
} else {
    // Значение отсутствует
}
```

Если после проверки нужно само значение, `if let` позволяет сразу дать
ему имя и не повторять извлечение через `!`.

<a id="optional-в-match"></a>

## Опциональные значения в `match`

В `match` можно отдельно обработать значение и его отсутствие:

```efen
let optionalNumber: Int? = 42

match optionalNumber {
    null: print("Значение отсутствует")
    let value?: print("Значение: ${value}")
}
```

С дополнительными условиями:

```efen
match optionalNumber {
    null: print("Нет значения")
    let value? where value > 0: print("Положительное: ${value}")
    let value? where value < 0: print("Отрицательное: ${value}")
    0?: print("Ноль")
    _: print("Другое")
}
```

<a id="optional-в-коллекциях"></a>

## Опциональные значения и коллекции

<a id="массив-optional-значений"></a>

### Массив значений, каждое из которых может отсутствовать

```efen
let numbers: [Int?] = [1, 2, null, 4, null, 6]

for number in numbers {
    if let value = number {
        print("Значение: ${value}")
    } else {
        print("Пропуск null")
    }
}
```

Исключение отсутствующих значений из последовательности:

```efen
let numbers: [Int?] = [1, 2, null, 4, null, 6]
let validNumbers = numbers.compactMap => number  // [1, 2, 4, 6]
```

<a id="optional-массив"></a>

### Массив, который может отсутствовать

```efen
let optionalArray: [Int]? = [1, 2, 3]

if let array = optionalArray {
    for item in array {
        print(item)
    }
}
```

<a id="dictionary-с-optional-значениями"></a>

### Словарь со значениями, которые могут отсутствовать

```efen
var userAges: [String: Int?] = [
    "Alice": 25,
    "Bob": null,  // Возраст неизвестен
    "Charlie": 30
]

if let age = userAges["Alice"] {
    if let value = age {
        print("Alice: ${value} лет")
    } else {
        print("Возраст Alice неизвестен")
    }
}
```

<a id="optional-в-функциях"></a>

## Опциональные параметры и результаты функций

<a id="optional-параметры"></a>

### Параметры, допускающие отсутствие значения

```efen
fn greet {
    param name: String?
    param title: String? = null
    let actualName = name ?? "Гость"
    if let shown = title {
        print("Здравствуйте, ${shown} ${actualName}")
    } else {
        print("Здравствуйте, ${actualName}")
    }
}

greet(name: "Иван")                    // "Здравствуйте, Иван"
greet(name: "Иван", title: "Доктор")   // "Здравствуйте, Доктор Иван"
greet(name: null)                      // "Здравствуйте, Гость"
```

<a id="optional-возвращаемое-значение"></a>

### Результат, который может отсутствовать

```efen
fn findFirst<T: ImplicitlyCopyable>(array: [T], predicate: (T) -> Bool) -> T? {
    for item in array {
        if predicate(item) {
            return item
        }
    }
    return null
}

let numbers = [1, 2, 3, 4, 5]
let firstEven = findFirst(array: numbers, predicate: (x) => x % 2 == 0)  // Int? = 2
let firstNegative = findFirst(array: numbers, predicate: (x) => x < 0)   // Int? = null
```

## Контекстное разворачивание через Coerce

Обычный `T?` сохраняет опциональный тип, когда контекст не требует другого:

```efen
let value = dictionary["key"]       // T?
let optional: T? = dictionary["key"]
```

Если связывание, параметр вызова или результат функции явно требует `T`,
компилятор ищет одну прямую стратегию `Coerce` для целевого `T`: у места `Coerce<read T?>`, у готового значения
`Coerce<own T?>`. Стандартная стратегия для места называется `OptionalOrThrow<T>`:

```efen
let required: T = dictionary["key"]
// OptionalOrThrow<T>.coerce(dictionary["key"])
```

Для места, то есть переменной, поля или элемента, `coerce(value: read T?) -> read<value!> T` возвращает псевдоним значения внутри опционального.
Копию копируемого значения даёт общее правило связывания ([стратегии](../strategies.md)).
Если `T?` — не место, а готовое значение (результат вызова, `take`), смотреть не на что: значение внутри уходит дальше
целиком, как любой результат функции, без копии и без новой памяти. Это даёт вторая стандартная стратегия,
`TakenOrThrow<T: Movable>`: `coerce(value: own T?) -> own T` (решение Edmond 2026-12-26):

```efen
fn find(id: Int) -> String? { /* тело не важно для примера */ }

fn title(id: Int) -> String {
    return find(id: id)              // строка из результата find уходит из title: владелец у неё один, копии нет
}

var name: String? = find(id: 1)
let shown: String = name             // name — место: shown — псевдоним, строка осталась в name
let moved: String = take name        // строка перешла к moved
```

Отсутствующее значение в обоих случаях бросает `MissingOptionalError`. Этот эффект участвует в
обычном выводе `throws`. Точное совпадение `T?` имеет приоритет, цепочки преобразований
не строятся, а без ожидаемого типа разворачивание не выполняется.

## Поле, заполняемое после конструктора

Отдельного типа с неявным извлечением значения `T!` в Efen нет. Поле, которое появляется
после конструктора, объявляется частью определённого
[состояния объекта](typestate.md): до перехода обращение к нему — ошибка компиляции.

```efen
class OrderService {
    state Setup {
        initial Unconfigured
        Configured
    }

    let repository: Repository {
        state Setup.Configured
    }

    fn setup(repo: Repository) state Setup.Unconfigured >> Setup.Configured {
        self.repository = repo
    }

    fn load(id: Int) -> Order state Setup.Configured {
        return self.repository.find(id)
    }
}
```

<a id="optional-map-и-flatmap"></a>

## Преобразования через `map` и `flatMap`

<a id="map"></a>

### Преобразование через `map`

Метод `map` преобразует присутствующее значение, сохраняя возможность его отсутствия:

```efen
let optionalNumber: Int? = 42
let doubled = optionalNumber.map => value * 2  // Int? = 84

let empty: Int? = null
let result = empty.map => value * 2  // Int? = null
```

<a id="flatmap"></a>

### Преобразование через `flatMap`

Если функция сама возвращает опциональный тип, `flatMap` не добавляет
ещё один уровень вложенности:

```efen
let optionalString: String? = "42"
let number = optionalString.flatMap => parseInt(value)  // Int?

// Без flatMap получили бы Optional<Int?>
let nested = optionalString.map => parseInt(value)  // Optional<Int?>: вложенный опциональный тип
```

## Лучшие практики

<a id="1-предпочитайте-optional-binding"></a>

<a id="1-предпочитайте-проверка-и-извлечение-значения"></a>

### 1. Объединяйте проверку и извлечение через `if let`

Проверка и извлечение по отдельности:

```efen
if user != null {
    print(user!.name)
}
```

Та же проверка со связыванием имени:
```efen
if let user = user {
    print(user.name)  // Безопасно
}
```

<a id="2-используйте-guard-для-ранних-выходов"></a>

### 2. Используйте `guard let` для ранних выходов

❌ **Плохо:**
```efen
fn process(data: Data?) {
    if data != null {
        // Вся логика вложена
        let d = data!
        // тело не важно для примера
    }
}
```

✅ **Хорошо:**
```efen
fn process(data: Data?) {
    guard let given = data else {
        return
    }

    // Логика на верхнем уровне
    // тело не важно для примера
}
```

<a id="3-используйте--для-значений-по-умолчанию"></a>

### 3. Задавайте значение по умолчанию через `??`

❌ **Плохо:**
```efen
let name: String
if let optionalName = optionalName {
    name = optionalName
} else {
    name = "Unknown"
}
```

✅ **Хорошо:**
```efen
let name = optionalName ?? "Unknown"
```

<a id="4-избегайте-forced-unwrapping-"></a>

### 4. Обрабатывайте ожидаемое отсутствие значения

❌ **Опасно:**
```efen
let value = optionalValue!  // Может упасть!
```

✅ **Безопасно:**
```efen
if let value = optionalValue {
    // Используем value
}
```

<a id="5-используйте-optional-chaining"></a>

### 5. Используйте Цепочка обращений с проверкой `null`

❌ **Плохо:**
```efen
if let person = optionalPerson {
    if let address = person.address {
        if let city = address.city {
            print(city)
        }
    }
}
```

✅ **Хорошо:**
```efen
if let city = optionalPerson?.address?.city {
    print(city)
}
```

<a id="6-не-злоупотребляйте-optional"></a>

### 6. Указывайте возможность отсутствия только там, где она нужна

❌ **Плохо:**
```efen
fn calculateArea(width: Int?, height: Int?) -> Int? {
    // Слишком много optional!
}
```

✅ **Лучше:**
```efen
fn calculateArea(width: Int, height: Int) -> Int {
    return width * height
}

// Optional только если действительно может отсутствовать
fn findArea(shape: Shape?) -> Int? {
    guard let given = shape else { return null }
    return given.width * given.height
}
```

## Внутреннее представление

Тип `T?` описывает значение типа `T`, которое может отсутствовать.
`T?` — короткая запись типа `Optional<T>`.

Способ хранения `T?` в памяти задаётся в типе и может зависеть от целевой платформы.
Отдельный признак наличия значения нужен не всегда: иногда отсутствие можно
обозначить неиспользуемым значением в представлении `T`. Генератор кода
соблюдает заданные типом правила хранения. При любом способе хранения значение и его
отсутствие должны оставаться различимыми.

```efen
let value: Int? = 42
let empty: Int? = null
```

Для вложенного типа `Optional<Optional<T>>` представление в памяти должно
различать три случая: внешнее значение отсутствует; внешнее значение есть,
но внутреннее равно `null`; оба уровня присутствуют и содержат значение `T`.

### Если внешнее значение — указатель

[Класс над внешним значением](../classes.md#класс-над-внешним-значением)
может хранить указатель из библиотеки C. Для такого типа представление
отсутствующего значения — нулевой указатель C (`NULL`). Это правило хранения
для конкретной группы типов: само значение `null` в Efen от этого не становится
указателем или числом `0`. Отдельный признак наличия значения не нужен:
`T?` занимает столько же памяти, сколько сам указатель.

Это правило действует для класса с `@abi(c)`, если у него нет `@c` либо
`@c` задаёт указательный тип C. Оно уже определено языком; объявлять для
такого класса объявление `type Optional<T>` с блоком хранения нельзя.

Если параметр `&out T?` позволяет функции C записать указатель в переменную
вызывающего, в C передаётся адрес этой переменной. Для указательного типа
`T*` соответствующий параметр C имеет тип `T**`.

### Если внешнее значение — целое число

Некоторые библиотеки C обозначают отсутствие ресурса специальным числом.
Например, допустимые дескрипторы файлов неотрицательны, а `-1` означает,
что дескриптора нет.

Модуль типа `T` может описать такое правило для `T?`:

```efen
type Optional<T> {
    representation Raw<I>
    null: c
}
```

Здесь `I` — целый тип, в котором хранится внешнее значение, а `c` — число,
обозначающее его отсутствие. Это может быть базовый целый тип, на который
наложено ограничение, или целый тип, названный через `typedef` в C.

Компилятор проверяет, что `c` не является допустимым значением `T`:
подставляет его в условие типа и требует результат `false`. Поэтому обычное
значение нельзя спутать с отсутствующим. Допустимые условия описаны
в разделе [«Фрагмент сравнений»](refinement-types.md#фрагмент-сравнений).

Например, если класс `File` хранит дескриптор типа `Descriptor`, модуль
может выбрать такое представление:

```efen
type Descriptor: Int32 { value >= 0 }

@platform(os: "linux")
public type Optional<File> {
    representation Raw<Int32>
    null: -1
}

var fds: [File?] = [null, null]
```

Здесь каждый элемент `fds` хранится как одно число `Int32`. Оба элемента
содержат `-1`, то есть ни один из них пока не содержит файл.

Пометка `@platform` позволяет задать разные правила для разных платформ.
Если такое представление не объявлено, используется обычное хранение
с отдельным признаком наличия значения. Этот признак также называют тегом.

Объявление `type Optional<T>` с блоком хранения задаёт только способ хранения уже
существующего типа. Новый отдельный тип при этом не создаётся:
`T?` и `Optional<T>` остаются одним типом.

<a id="как-хранится-вложенный-optional"></a>

### Как хранится вложенный опциональный тип

У `Optional<T?>` два уровня, поэтому одного обозначения `null` недостаточно.
Нужно различать три случая:

| Состояние | Как оно хранится |
|---|---|
| Внешнее значение отсутствует | Отдельный признак внешнего уровня указывает на отсутствие |
| Внешнее значение есть, внутреннее отсутствует | Внешний уровень отмечен как присутствующий; внутри хранится `NULL` или специальное число |
| Оба значения присутствуют | Внешний уровень отмечен как присутствующий; внутри хранится обычное значение `T` |

Таким образом, если внутренний `T?` использует `NULL` или специальное число,
это обозначение относится только к внутреннему уровню. Для внешнего уровня
добавляется отдельный признак.

<a id="сравнение-optional"></a>

## Сравнение опциональных значений

```efen
let a: Int? = 42
let b: Int? = 42
let c: Int? = null

print(a == b)  // true
print(a == c)  // false
print(c == null)  // true
```

Сравнение с обычными значениями:

```efen
let optional: Int? = 42
print(optional == 42)  // true (автоматическое преобразование)
```

<a id="optional-и-generics"></a>

## Опциональные типы в обобщённом коде

Опциональный результат может зависеть от параметра типа:

```efen
fn findFirst<T: ImplicitlyCopyable>(array: [T], predicate: (T) -> Bool) -> T? {
    for item in array {
        if predicate(item) {
            return item
        }
    }
    return null
}

fn findLast<T: ImplicitlyCopyable>(array: [T], predicate: (T) -> Bool) -> T? {
    for item in array.reversed() {
        if predicate(item) {
            return item
        }
    }
    return null
}
```

`return item` возвращает элемент копией, потому что `T` — `ImplicitlyCopyable`. Для другого `T` привязка цикла —
псевдоним элемента, и вернуть её владеющим результатом нельзя: при `T: Copyable` пишут `return copy item`
([связывание существующего значения](ownership.md#связывание-существующего-значения), правило 6).

<a id="ошибки-и-optional"></a>

## Отсутствие значения и ошибки

Опциональный тип используется для простых случаев отсутствия значения.
Для ошибок используйте [Result<T, E>](variant.md) или [throws](../throws.md):

```efen
// ✅ Optional - для простого отсутствия значения
fn findUser(id: Int) -> User? {
    return database.find(id)  // Может не найти
}

// ✅ Result - для операций с возможными ошибками
fn loadUser(id: Int) -> Result<User, DatabaseError> {
    // тело не важно для примера
}

// ✅ Throws - для исключительных ситуаций
fn loadUser(id: Int) -> User throws DatabaseError {
    // тело не важно для примера
}
```

## См. также

| Продолжить чтение | Что описано |
|---|---|
| [Проверка через `if let`](../blocks/if.md) | Как выполнить код, если значение присутствует |
| [Ранний выход через `guard let`](../blocks/guard.md) | Как завершить обработку, если значения нет |
| [Сопоставление с образцом](../blocks/match.md) | Как разобрать случаи наличия и отсутствия значения |
| [Размеченные объединения: `variant`](variant.md) | `Result<T, E>` и другие типы с именованными вариантами, каждый из которых может хранить свои данные |
| [Перечисления: `enum`](enum.md) | Конечный набор именованных значений без дополнительных данных у каждого значения |
| [Обработка исключений](../throws.md) | Как сообщать об ошибках через `throws` и обрабатывать их |
