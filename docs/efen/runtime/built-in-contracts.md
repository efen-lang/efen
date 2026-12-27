# Встроенные контракты

[Runtime языка Efen](README.md) · [Правила контрактов](../contracts.md)

Встроенные контракты описывают свойства типов, которые учитывает компилятор:
создание и уничтожение значений, управление памятью, сравнение, вызов значений, генераторы и ограничения на передачу
между потоками. Все они объявлены в файлах `lang::`, кроме `Allocatable` и `FixedSize` слоя `memory`. Ниже приведены
правила отдельных контрактов.

## TypeContract

Базовый контракт для всех типов данных.

```efen
contract TypeContract {

    enum TypeKind {
        Primitive,
        Structure,
        Class,
        Interface,
        Service,
        Context,
        Aspect,
        TypeDef,
        Pointer,
        Generic
    }

    var name: String
    var kind: TypeKind
    var size: Size
}
```

<a id="family"></a>

## Атрибут `@family`

`@family` у объявления контракта делает его контрактом всей иерархии. Соблюдает такой контракт только корень иерархии:
класс, `open variant`, `open enum`; соответствие действует на всех наследников.

- Строка `conforms` контракта `@family` у наследника — ошибка компиляции.
- Наследник переопределяет методы контракта; вызов идёт к методу фактического класса объекта.
- Статические требования наследник реализует по правилу статических членов
  ([статический член через `Self`](../contracts.md#статический-член-через-self)).
- Остальные контракты, без `@family`, наследник добавляет себе сам своей строкой `conforms`.

Контракты `@family` в `lang::`: `Disposable`, `ArcClass`, `OpenClass`, `ThreadBound`. Аллокатор иерархии тоже
выбирает корень ([аллокатор одного типа](../memory/allocator.md#аллокатор-одного-типа-memoryallocatortypetype)).

```efen
@family
contract Disposable {
    mut fn dispose nofail
}
```

Атрибут `@family` и тег видимости `family` ([видимость](../visibility.md)) — разные вещи: первый относится к
объявлению контракта, второй расширяет множество объектов вызова члена класса.

## ImplicitlyDestroyable

Контракт `lang::`: компилятор может уничтожить значение такого типа в точке, которую программа не называет (конец
области, `removeAll`, перезапись). Уничтожение — вызов `destroy`; для FLOW конец значения — этот вызов.

```efen
contract ImplicitlyDestroyable {
    static fn destroy(value: own Self) nofail
}
```

- **Стратегия у каждого типа.** Это обычный контракт: тип соответствует ему через стратегию, как `HashKey`. Строки
  `allow implementations` у контракта нет. Стратегия по умолчанию — в рантайме: она уничтожает значение по полям и
  вызывает деструктор класса. Для открытой иерархии стратегия обращается к описателю класса `ClassDescriptor`
  ([OpenClass](#openclass)).
- **Нет стратегии — не ошибка.** Значение типа без стратегии обязано быть израсходовано на каждом пути: явным
  деструктором, `take` в параметр, поле или результат `own` и другими способами
  ([Disposable](../disposable.md#implicitlydestroyable)).
- **`nofail`.** Неявный деструктор не бросает. Тип, деструктору которого нужно бросать, пишет явный деструктор и
  контракту не соответствует ([Destructible](#destructible)).
- **Рекурсивные типы.** Соответствие читается по объявлению. У типа, который хранит значения своего же типа
  (`class Node { var children: [Node] }`), поля проверяются в предположении, что сам тип соответствует: берётся
  наибольшая неподвижная точка, цикла нет.
- **Где требуется.** Слоты `thread var` и `static var` требуют `ImplicitlyDestroyable`: при завершении потока и
  программы нет выхода, на котором программа расходовала бы значение. Значение с явным деструктором в таком слоте —
  ошибка компиляции. Обобщённый метод, который уничтожает элемент, не возвращая его, пишет
  `requires T conforms ImplicitlyDestroyable`.

Порядок уничтожения у класса: сначала все пользовательские деструкторы, от наследника к базе, затем один `dispose`
фактического класса ([Disposable](#disposable)), затем поля, затем память (`deallocate` аллокатора). У структуры
`dispose` один ([освобождение структуры](../disposable.md#освобождение-структуры-disposable)).

## Disposable

Контракт `lang::` с атрибутом `@family`: низкоуровневый этап освобождения ресурсов. `dispose` вызывает только
уничтожение значения; обычным вызовом он не вызывается и исключений не бросает. У класса строку `conforms Disposable`
пишет только корень иерархии; наследник может переопределить `dispose`, и уничтожение вызывает один `dispose`
фактического класса, а не цепочку по уровням. У структуры его пишет стратегия:
`implements Disposable` и тело `fn dispose` ([освобождение структуры](../disposable.md#освобождение-структуры-disposable)).

```efen
@family
contract Disposable {
    mut fn dispose nofail
}
```

## Constructible

Пустой контракт `lang::`. Класс или стратегия структуры, у которых есть пользовательские конструкторы
`@constructor`, пишут `conforms Constructible`; без этой строки `@constructor` — ошибка компиляции. У такого класса
нет создания из полей: объект создаётся только конструктором. Класс без `Constructible` создаётся из полей
(`Box(value: 10)`): это запись данных, пользовательский код не выполняется
([классы](../classes.md#определение-класса)). Создание только конструктором — значение `Constructible` для класса:
у структуры форма с полями остаётся конструктором по умолчанию рядом с объявленными в стратегии
([правила выбора стратегии](../strategies.md#правила-выбора-стратегии)).

```efen
contract Constructible {
}
```

## Destructible

Пустой контракт `lang::`. Класс, который пишет деструктор `@destructor`, пишет `conforms Destructible`; без этой
строки `@destructor` — ошибка компиляции. `Disposable` контракта `Destructible` не требует.

```efen
contract Destructible {
}
```

У класса ровно один деструктор без параметров: написанный или построенный компилятором.

- **Неявный** — `@destructor fn deinit`. Он `nofail`, и его вызывает компилятор через
  [`ImplicitlyDestroyable.destroy`](#implicitlydestroyable).
- **Явный** — `@destructor(explicit) own fn имя`. Его вызывает только программа; компилятор не вызывает его нигде, на
  пути исключения тоже. Значение с явным деструктором, которое на ребре исключения не закрыто, — ошибка. Программа
  пишет `defer` сразу после создания значения; исключение из явного деструктора на раскрутке — исключение из `defer`
  ([исключения](../throws.md), правило 5).
- Компилятор строит деструктор, если все поля класса уничтожаются неявно. Иначе класс пишет свой деструктор, который
  расходует такие поля, или его деструктор явный.
- Наследник базы с неявным деструктором обязан иметь неявный деструктор, написанный или построенный; иначе ошибка в
  объявлении наследника.
- Прочие способы закрыть объект (`sqlite3_close` с условием, `pthread_join(value:)`) — обычные `own fn`, не
  деструкторы.

```efen
class LogFile {
    conforms Destructible

    var handle: Int32

    @destructor(explicit)
    own fn close throws IOError {
        // тело не важно для примера
    }
}

let log = openLog(path)
defer (take log).close()          // выполняется и на выходе исключением
```

Объект, который не стал целым, пользовательский деструктор не получает и кончается своими записанными полями. Исключение —
особый деструктор `@destructor fn deinit(self: mut Self.Partial)`: он вызывается и для такого объекта. У каждого
класса неявно есть две проекции: `Self.Uninit` (ничего не записано) и `Self.Partial` (неизвестно, что записано). К
полю `Self.Partial` обращаются только после проверки `self.поле is Initialized`; в ветке после проверки поле — обычное
записанное. Проверка — вопрос к компилятору: он строит копию деструктора на каждый набор записанных полей, в рантайме
ничего не хранится.

```efen
class Session {
    conforms Constructible, Destructible

    var log: [+String]
    var peer: String

    @constructor
    fn init(peer: String) -> Self throws ConnectError {
        self.log = []
        self.peer = connect(peer)                   // бросает: объект остаётся без peer
    }

    @destructor
    fn deinit(self: mut Self.Partial) {         // и для объекта, конструктор которого вышел исключением
        if self.log is Initialized {
            self.log.removeAll()                 // здесь log — обычное записанное поле
        }
    }
}
```

## OpenClass

Контракт `lang::` с атрибутом `@family`, без требований. Корень иерархии с `open class` пишет `conforms OpenClass`;
без этой строки `open` у корня — ошибка компиляции, наследники соответствуют ему через корень. Описатель класса в
объекте, по которому работают переопределённые методы, интерфейсные таблицы наследников и `catch` по классу, даёт
аспект извне ([реализация извне](../contracts.md#реализация-извне)), по умолчанию `ClassDescriptor` из среды
выполнения. Отдельного контракта описателя нет: аспект `ClassDescriptor` реализует для иерархии
`ImplicitlyDestroyable`, `ClassOf`, `Is` и `As`. О классе FLOW знает только отношение методов базы и наследника:
переопределение сохраняет сигнатуру базы.

```efen
@family
contract OpenClass {
    allow implementations from runtime, std
}
```

## ArcClass

Класс с автоматическим подсчётом ссылок объявляет `conforms ArcClass` у корня иерархии; контракт с атрибутом
`@family`, наследники получают счётчик от корня. Сам контракт не требует членов. Поле счётчика, операции `retain` и
`release` ([ArcOperations](#arcoperations)) и соответствие `Cloneable` даёт аспект извне
([реализация извне](../contracts.md#реализация-извне)). Классы со счётчиком — пакет std, не рантайм
([роли lang, рантайма и std](lang-roles.md)).

ARC означает автоматический подсчёт ссылок: компилятор вставляет вызовы
`retain` и `release` при появлении и исчезновении владельцев. `let b = a` у объекта со счётчиком — копия указателя и
`retain(a)`. Обычный счётчик неатомарный. Правила для общего счётчика описаны в статье
[об общей памяти](../shared.md).

```efen
@family
contract ArcClass {
    allow implementations from std
}
```

## ArcOperations

Контракт, который реализует аспект подсчёта ссылок, а не класс. Вызовы `retain` и `release` расставляет компилятор;
программа их не пишет ([поддержка объектов](object-support.md)).

```efen
contract ArcOperations {
    static fn retain(value: read Self)                // счётчик + 1, ничего не возвращает
    static fn release(value: own Self) nofail         // счётчик − 1; на нуле деструктор, затем память
}
```

`retain` получает объект с правом `read` и пишет скрытый счётчик через скрытую проекцию
([скрытая проекция](../types/projection.md#скрытая-проекция)).

## ThreadBound

Контракт `lang::` с атрибутом `@family`, без обязательных членов. Значение такого типа можно
использовать только в допустимом для него потоке. Тип с собственной привязкой
объявляет `conforms ThreadBound` явно, у иерархии — корень.

Если привязанный к потоку тип находится в поле, элементе коллекции, захвате
замыкания или поле `layout`, ограничение распространяется и на содержащий
его тип. Явное объявление соответствия в этом случае не требуется.
Если тип не привязан к потоку ни сам по себе, ни из-за содержимого,
это ограничение не действует. Подробнее —
[привязка к потоку](../shared.md#привязка-к-потоку-threadbound).

```efen
@family
contract ThreadBound {
}
```

Значение `ThreadBound` не передают в многопоточную корутину, тело `offload`,
поле `shared` или объект `shared layout`. Обобщённый код, который передаёт туда
значение параметра типа, проверяется при инстанциации.

```efen
@abi(c) class sqlite3 {
    conforms ThreadBound          // соединение SQLite в режиме NOMUTEX
    // остальные объявления не важны для примера
}
```

<a id="is-as-classof"></a>

## Is, As, ClassOf

Контракты `lang::`, через которые работают `is`, `as?` и `as` над объектами классов и интерфейсными значениями
([проверка типа](../is.md#проверка-типа-во-время-выполнения)). Их реализуют статические стратегии; тип выбирает
стратегию по общим правилам ([выбор стратегии](../strategies.md#правила-выбора-стратегии)). Для открытой иерархии их
реализует аспект `ClassDescriptor` ([OpenClass](#openclass)), стандартные стратегии даёт среда выполнения.
Объединения, `enum`, `variant` и `T?` проверяет компилятор по тегу; эти контракты их не касаются.

```efen
contract Is<Source, Target> {
    for Source
    static fn is(value: read Source) -> Bool nofail
        ensures result == (lang::typeOf(value) <= Target)
}

contract As<Source, Target> {
    for Source
    // тот же объект с типом Target; результат держит доступ аргумента
    static fn as(value: read Source) -> read<value> Target nofail
        requires lang::typeOf(value) <= Target
}

contract ClassOf<Source> {
    for Source
    static fn getClass(value: read Source) -> ClassRef<Source> nofail
        ensures result == lang::typeOf(value)
}
```

- `for Source` называет целью стратегии параметр-тип контракта
  ([строка `for P`](../contracts.md#цель-стратегии-строка-for-p)).
- `lang::typeOf(e)` — общий терм «случай значения» `e`, один для классов, вариантов и `enum`: FLOW знает случаи, а
  не классы, и читает по этому терму ветви. У объекта класса случай — его класс; `typeOf(e) <= T` — проверка
  диапазона номеров для класса `T` и принадлежность для интерфейса `T`. Второго имени у терма нет. Это единственное
  правило, которое FLOW нужно для этих контрактов; в коде `typeOf` не вызывают.
- `ensures` стоит в контракте. FLOW доказывает его на теле каждой стратегии, когда компилирует её код, и пользуется
  доказанным фактом в каждой проверке. Стратегии доказывают его из примитивов `lang`, у которых то же условие; эти
  примитивы — доверенная основа.
- `ClassRef<Source>` — описатель класса: `Source` или его наследника. У открытого класса он в объекте
  ([OpenClass](#openclass)); у финального класса, реализующего интерфейс, — единый на программу символ в слове 0 его
  интерфейсных таблиц, в объекте ничего нет.
- Право и источник у `As.as` здесь записаны для `read`; формы для `edit` и `mut` следуют общим правилам доступа
  ([области доступа](../types/access-regions.md)).

Класс становится интерфейсом неявно, по ожидаемому типу; эту операцию даёт контракт `lang::Extract<Class>`
([интерфейсы](../interfaces.md)).

## Equatable

Контракт `lang::` сравнения по содержанию ([контракты операторов](lang-roles.md#контракты-операторов)). Для объектов
класса это отдельное сравнение: программист пишет его сам и вызывает явно, `a.equals(other: b)`, а `==` сравнивает
сами объекты ([операторы](../operators.md)).

`enum` соответствует контракту без записи. Структура и `variant` соответствуют, когда пишут `conforms Equatable`, класс —
когда пишет эту строку и свой `equals`.

```efen
contract Equatable {
    read fn equals(other: read Self) -> Bool nothrows
}
```

## HasEquality

Контракт `lang::` ограничения «значения типа можно сравнить через `==`». Членов у него нет: обобщённый код с
`T: HasEquality` получает `==` и `!=`, но не `equals`.

```efen
contract HasEquality { }

fn same<T: HasEquality>(a: read T, b: read T) -> Bool {
    return a == b
}
```

Соответствие выводит компилятор, тип его не пишет. Ему соответствуют:

- всё, что соответствует `Equatable`;
- любой класс: его объекты сравниваются как один объект или два;
- optional от такого типа.

Значение интерфейса не соответствует: `==` у него нет.

Этого ограничения требуют `==` массивов, срезов, `Vector`, `Range` и значений словаря, а также `contains` и `indexOf`.
Поэтому `[User] == [User]` ничего от класса `User` не требует и сравнивает сами объекты, даже если класс пишет свой
`equals`.

## HashKey

Контракт `lang::` ключа словаря и элемента `Set` ([словари](../types/dictionaries.md#ключ-словаря)): `sameKey` говорит,
один ли это ключ, `keyHash` — его хеш. С `==` и с `equals` контракт не связан: тип, который пишет `HashKey`, пишет оба
метода. У одного ключа один хеш.

```efen
contract HashKey {
    read fn sameKey(other: read Self) -> Bool nothrows
    read fn keyHash -> Int nothrows

    invariants {
        forall a, b: Self { a.sameKey(other: b) ==> a.keyHash() == b.keyHash() }
    }
}
```

Закон в `invariants` — утверждение для доказателя: FLOW доказывает его для типа, который соблюдает контракт, а
недоказанный закон даёт уведомление, не ошибку.

Кто соответствует без записи:

- целые числа, `Bool`, `Char` и `String` — по стратегиям `lang::`, их `sameKey` — это `==`;
- класс, который `HashKey` не пишет и не получает от базы, — по адресу объекта: ключ тот же, если это один объект.

Остальные типы (структура, `enum`, `variant`) ключом становятся, когда пишут `HashKey`.

## Callable

Контракт `lang::` вызова значения типа функции `F`.

```efen
contract Callable<F: FunctionType> {
    F.kind fn call(...arguments: F.arguments) -> F.result F.effects
}
```

- Вызов значения `f(a, b)` — `Callable<F>.call`. Вызов функции по имени идёт прямо по её прототипу, без контракта.
- Стратегии `call` для `Closure` и `Function<F>` — код рантайма ([что компилятор берёт у рантайма](lang-roles.md)).
- Вызов адреса кода внутри такой стратегии — примитив генерации кода.

## Optional

`T?`, `[T]` и `[K: V]` — встроенный сахар компилятора для `Optional<T>`, `Array<T>` и `Dictionary<K, V>`; обычным
объявлением (`alias`) его не записать. Контракты операций над ними объявлены в `lang::`, типы и стратегии даёт рантайм
([опциональные типы](../types/optional.md)). Операции `Optional<T>`, которые читает компилятор:

```efen
read fn hasValue -> Bool nothrows
Access<self.value> fn unwrap -> &Access<self.value> T throws only MissingOptionalError
    ensures throws MissingOptionalError <==> !hasValue()
```

- `x != null` — `x.hasValue()`, `x!` — `x.unwrap()`, `if let` — `hasValue`, затем `unwrap`.
- `unwrap` берёт право параметром `Access`: ссылка на значение несёт право, с которым взят опциональный слот. Под
  `edit o` запись `o!.name = "b"` — запись в значение, под `read o` — ошибка.
- Разворачивание по ожидаемому типу даёт у места стратегия `OptionalOrThrow` — псевдоним значения; копию копируемого
  значения даёт общее правило при связывании. Готовое значение (результат вызова, `take`) забирает `TakenOrThrow`:

```efen
static fn coerce(value: read T?) -> read<value!> T throws MissingOptionalError    // OptionalOrThrow
static fn coerce(value: own T?) -> own T throws MissingOptionalError              // TakenOrThrow
```

<a id="generator"></a>

## Generator и ResumableGenerator

Контракты `lang::` генераторов ([генераторы](../generators.md)). Генератор без `resume` соблюдает `Generator`,
генератор с `resume` — `ResumableGenerator`.

```efen
contract Generator<Yielded, Completed> {
    state Run {
        initial Suspended
        Completed
        Failed
        Drained
    }

    mut fn next -> own GeneratorStep<Yielded, Completed>
        requires self is Run.Suspended
        ensures match result {
            .yielded: self is Run.Suspended
            .completed: self is Run.Completed
        }                                                       // выход исключением: self is Run.Failed
    mut fn takeResult -> own Completed
        requires self is Run.Completed
        ensures self is Run.Drained
    own fn close                                                // закрывает досрочно: выполняет живые defer
}

contract ResumableGenerator<Yielded, Resumed, Completed> {
    state Run {
        initial NotStarted
        Suspended
        Completed
        Failed
        Drained
    }

    mut fn start -> own GeneratorStep<Yielded, Completed>
        requires self is Run.NotStarted
        ensures match result {
            .yielded: self is Run.Suspended
            .completed: self is Run.Completed
        }                                                       // выход исключением: self is Run.Failed
    mut fn next(value: own Resumed) -> own GeneratorStep<Yielded, Completed>
        requires self is Run.Suspended
        ensures match result {
            .yielded: self is Run.Suspended
            .completed: self is Run.Completed
        }                                                       // выход исключением: self is Run.Failed
    mut fn takeResult -> own Completed
        requires self is Run.Completed
        ensures self is Run.Drained
    own fn close                                                // закрывает досрочно: выполняет живые defer
}
```

- Порядок вызовов — состояния типа: блок `state` в контракте разрешён, и тип, который соблюдает контракт, обязан
  реализовать его состояния ([типы-состояния](../types/typestate.md#контракты)). `next` и `start` требуют
  приостановленного (у `start` — ещё не начатого) генератора, `takeResult` — завершённого и переводит его в `Drained`.
- Итог отдаёт только `takeResult`: у шага `.completed` поля итога нет.
- `start()` у генератора без `resume` — ошибка компиляции.
- Генератор возвращает итератор — `mut`-объект. Право в заголовке `for` относится только к тому,
  что генератор захватывает: `for x in read g`. Позицию обход держит исключительно на время цикла: второй обход того
  же генератора внутри цикла — ошибка.
- Исключение из тела выходит из `start` или `next` и оставляет генератор в `Run.Failed`; в `Failed` вызов `start`,
  `next` и `takeResult` — ошибка. Переход действует при любом исключении тела, поэтому его задаёт правило контракта,
  а не строка `ensures throws E ==> …`: она называет одно исключение из списка `throws`.
- Уничтожение приостановленного генератора — `ImplicitlyDestroyable.destroy` его стратегии: оно выполняет живые
  `defer`. `close()` закрывает генератор досрочно и делает то же по вызову программы; у генератора с небросающей
  очисткой это обычный метод `own`, а не второй деструктор. У генератора, очистка которого у какого-либо `yield`
  может бросить, стратегии `ImplicitlyDestroyable` нет: `close()` — его явный деструктор, и программа закрывает
  генератор, как любое значение с явным деструктором, `defer (take g).close()`; иначе ошибка компиляции
  ([уничтожение генератора](../generators.md#уничтожение-приостановленного-генератора)).

## Allocatable

Контракт слоя `memory` без обязательных членов: значения типа получают память от
аллокатора. Соответствие выводит компилятор, строку `conforms Allocatable` не
пишут. Соответствуют классы и структуры строк `set` уровня `layout`; область
`Area<T>` не соответствует: она описывает память и никогда её не берёт
([область не берёт памяти](../memory/allocator.md#область-не-берёт-памяти)).

```efen
contract Allocatable {
}
```

Контракт ограничивает параметр стратегии одного типа:
`contract AllocatorType<Type: Allocatable>`. Поэтому `AllocatorType<Area<T>>` —
ошибка компиляции по обычному правилу ограничения параметра
([аллокатор одного типа](../memory/allocator.md#аллокатор-одного-типа-memoryallocatortypetype)).

## FixedSize

Контракт слоя `memory` без обязательных членов: все значения типа одного размера,
`sizeOf(Type)`. Соответствие выводит компилятор, строку `conforms FixedSize` не
пишут. Соответствуют финальный класс и `X.Item` множества, ни один вид которого
не задаёт свой размер сам. Иерархия открытого класса не `FixedSize`.

```efen
contract FixedSize {
}
```

Контракт входит в условие `requires Type conforms FixedSize ==> size == sizeOf(Type)`
у `allocate` и `tryAllocate` стратегии одного типа: такому типу компилятор
передаёт ровно `sizeOf(Type)`. Пул слотов одного размера
объявляет параметр `<T: Allocatable & FixedSize>`. Тип динамического размера
объявляет статический метод `sizeOf` над полями размера, и FLOW доказывает, что
метод согласован с инвариантом размера типа
([область с разным шагом](../memory/layout/declaration.md#область-с-разным-шагом)).

## KnownSize

Контракт слоя `memory` без обязательных членов: размер значения известен до того, как значение создано. Соответствие
выводит компилятор. Соответствуют тип `FixedSize`, обычная структура и вариант (их размер один), и тип динамического
размера, который объявляет статический метод `sizeOf` над полями размера. Это ограничение параметра
`AllocatorType<Type: KnownSize>`: стратегия одного типа размещает и элемент косвенной формы массива, обычную
структуру ([два параметра памяти](../memory/allocator.md#два-параметра-памяти)).

```efen
contract KnownSize {
}
```

## Freezable

Контракт-обещание `lang::` без методов: значение типа допускает заморозку в слот `immutable T`. Обещание — тип не
пишет ничего скрытого: каждый его `read`-метод ничего не пишет, чтение не меняет ни счётчик, ни кэш.
Соответствие вычисляется по полям, элементам, захватам и полям `layout`, строку не
пишут. Тип со [скрытой проекцией](../types/projection.md#скрытая-проекция) не `Freezable`. `conforms Freezable` пишет
только класс над внешним значением, и компилятор сверяет её с объявлениями его внешних методов
([неизменяемость](../immutability.md#внешние-значения)). Заморозка кода не выполняет: метода у контракта нет.

```efen
contract Freezable {
}
```

## IndirectExtensions

Контракт `lang::` без требований. Корень открытого `variant` пишет `conforms IndirectExtensions`, чтобы
данные случаев его расширений лежали в куче и размер корня не зависел от программы ([схемы
хранения](../types/variant.md#схемы-хранения)).

```efen
open variant Shape {
    conforms IndirectExtensions
    dot
}
```

## Копирование и перемещение

`Movable`, `Copyable`, `ImplicitlyCopyable` и `Cloneable`, а также операторы
`take`, `copy` и `clone` описаны в [операциях над значениями](value-operations.md).

---

[Документация](../README.md) · [Контракты](../contracts.md) · [Runtime языка Efen](README.md) · [Память](../memory/README.md)
