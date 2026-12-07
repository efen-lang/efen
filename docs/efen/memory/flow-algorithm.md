# Безопасная работа с памятью: алгоритм FLOW

[Память](README.md) · [Владение и доступ](../types/ownership.md) · [Правила доступа к памяти](memory-rules.md)

Алгоритм Efen FLOW позволяет гарантировать безопасную работу с памятью, уничтожение памяти и отсутствие висячих
указателей. Третья версия алгоритма основывается лишь на нескольких принципах и нескольких понятиях, из которых
получается богатый набор сложных правил.

Примеры ниже используют такие объявления:

```efen
struct Parcel {
    var weight: Int
    var size: Int
}

struct Counter {
    var value: Int
}

struct Holder {
    var inner: Counter
    var spare: Parcel?
}

fn makeCounter() -> own Counter {
    return Counter(value: 7)
}

fn consume(parcel: own Parcel) {
    // функция принимает обязанность уничтожить parcel
}
```

## Время жизни

Время жизни — знание о том, когда память будет уничтожена.

```efen
fn show() {
    let counter = makeCounter()   // память Counter создана, её держит counter
    print(counter.value)
}                                 // counter кончилась: на память никто не указывает, она уничтожается
```

FLOW знает точку уничтожения из текста функции: счётчика во время выполнения нет.

```mermaid
flowchart LR
    counter["counter"] --> S["слот: Counter(value: 7)"]
    S -. "counter кончилась, указателей нет" .-> D(["уничтожение"])
```

## Область контроля

Область контроля — это совокупность кода, которая знает о том, какая переменная хранит указатель на какую память, и
знает время жизни памяти. Обычно область контроля — это либо функция, либо `layout`.

Память, записанная в контейнер, который сам остаётся в области контроля, из неё не выходит:

```efen
fn store() {
    var holder = Holder(inner: makeCounter(), spare: null)
    let parcel = Parcel(weight: 1, size: 2)
    let view = &read parcel.size   // ссылка в часть значения parcel
    holder.spare = take parcel     // память перешла в поле holder, но holder — переменная функции
    print(view)                    // допустимо: память в области контроля, view идёт за значением в holder.spare
}
```

```mermaid
flowchart LR
    subgraph AC["область контроля: функция store"]
        holder["holder.spare"] --> S["слот: Parcel(weight: 1, size: 2)"]
        view["view = &read parcel.size"] --> S
        parcel["parcel (пуста после take)"]
    end
```

## Принцип выхода из области контроля

Если память по тем или иным причинам покидает область контроля, FLOW обязан доказать и обеспечить отсутствие висячих
ссылок.

```efen
fn give() {
    let parcel = Parcel(weight: 1, size: 2)
    let view = &read parcel.size
    consume(parcel: take parcel)   // память покидает область контроля: ею распоряжается consume
    print(view)                    // ошибка: view указывает в память, которая ушла из функции
}
```

```mermaid
flowchart LR
    subgraph AC["область контроля: функция give"]
        view["view = &read parcel.size"]
        parcel["parcel (пуста после take)"]
    end
    C["consume(parcel:)"] --> S["слот: Parcel(weight: 1, size: 2)"]
    view -. "висячая ссылка: ошибка" .-> S
    parcel -- "take parcel" --> C
```

Память покидает область контроля, когда её контейнер становится доступен коду, о котором функция этого не знает:
параметру `own`, вызову без сводки, полю, которое переживёт функцию, результату на выходе.

## Память без ссылок уничтожается

Память, на которую никто не ссылается, уничтожается. Время жизни рассчитывается алгоритмом FLOW, а компилятор
вызывает деструктор, если возможно.

```efen
fn rebind() {
    var current = Parcel(weight: 1, size: 2)
    let alias = current                   // alias указывает на ту же память
    current = Parcel(weight: 3, size: 4)  // current получает новую память; прежнюю держит alias
    print(alias.weight)                   // 1
}                                         // alias кончилась: прежняя память уничтожается здесь
```

Если бы `alias` не было, прежнее значение `current` уничтожилось бы в строке записи. Так же, как псевдоним, прежнюю
память держит ссылка внутрь значения, взятая в этой функции (`let weight = &current.weight`): пока ссылка может
быть использована, память жива. Параметр с источником пришёл снаружи: функция не знает, куда он указывает, и
памяти он не держит.

```mermaid
flowchart LR
    subgraph before["let alias = current"]
        current1["current"] --> S1["слот 1: Parcel(1, 2)"]
        alias1["alias"] --> S1
    end
    subgraph after["current = Parcel(weight: 3, size: 4)"]
        current2["current"] --> S2["слот 2: Parcel(3, 4)"]
        alias2["alias"] --> S3["слот 1: Parcel(1, 2)"]
    end
    before --> after
```

## Модель слотов

FLOW использует модель слотов. Слот — логическая виртуальная ячейка памяти, на которую можно указывать. FLOW следит
за тем, какие переменные указывают на слот. Если слот удерживает память, но на него больше никто не указывает,
память освобождается. Если слот теряет память, в таком случае FLOW обязан гарантировать, что нет висячих указателей.

Слот живёт в пределах функции, а не блока. Переменная блока кончается, а слот её значения остаётся, пока в него
указывает ссылка:

```efen
fn pick(fallback: read Counter, ready: Bool) {
    var view = &read fallback.value
    if ready {
        let local = makeCounter()
        view = &read local.value    // ссылка в слот значения local
    }                               // local кончилась; слот держит скрытая переменная, связанная с view
    print(view)                     // допустимо
}
```

```mermaid
flowchart LR
    subgraph F["функция pick: слоты живут до выхода"]
        subgraph B["блок if"]
            local["local (кончается в конце блока)"]
        end
        view["view = &read local.value"] --> S["слот: Counter(value: 7)"]
        hidden["скрытая переменная"] --> S
        local -. "до конца блока" .-> S
    end
```

Слот теряет память при `take` его части. До выхода из функции слот получает новое значение:

```efen
fn rotate(holder: mut Holder) {
    let previous = take holder.inner                     // слот holder.inner потерял память
    holder.inner = Counter(value: previous.value + 1)    // записан снова: висячих указателей нет
}
```

## Ссылки

FLOW позволяет использовать ссылки на переменные или на элементы структур данных. Ссылка на переменную работает так
же, как и в C, при условии, что FLOW может доказать безопасность памяти для неё. То есть FLOW чётко знает время
жизни и гарантирует, что память не может выйти из области контроля.

Ссылка на переменную (`&items`) называет переменную. Ссылка на элемент или поле (`&items[0]`, `&parcel.size`) указывает в память значения и
идёт за ним:

```efen
fn follow() {
    var items = [Parcel(weight: 1, size: 2)]
    let whole = &items           // ссылка на переменную items
    let head = &items[0]         // ссылка на элемент
    let moved = take items       // значение перешло в moved
    print(head.weight)           // допустимо: head идёт за значением
    print(whole)                 // ошибка flow.moved: переменная items пуста
}
```

Ссылка на переменную живёт не дольше переменной:

```efen
fn outlive(fallback: read Counter) {
    var view = &read fallback
    {
        let local = makeCounter()
        view = &read local       // ссылка на переменную local
    }                            // local кончилась
    print(view.value)            // ошибка: переменной, которую называет view, больше нет
}
```

```mermaid
flowchart LR
    whole["&items"] --> V["переменная items"]
    V --> S["слот значения: [Parcel]"]
    head["&items[0]"] --> E["слот элемента 0"]
    S --- E
    moved["moved = take items"] --> S
    V -. "после take: пуста, чтение через &items — flow.moved" .-> X(["пусто"])
```

Ссылку можно сохранить в поле структуры, тип которой называет источник (`Src: Origin`). FLOW проверяет ссылку в
каждой точке, где её читают. Поле-заимствование числа (`read<Src> Int`) хранило бы копию, и FLOW её не отслеживает,
поэтому поле пишется ссылкой:

```efen
struct View<Src: Origin> {
    let size: &read<Src> Int
}

fn inspect() {
    let parcel = Parcel(weight: 1, size: 2)
    let view = View(size: &parcel.size)        // поле-ссылка: хранит адрес parcel.size
    print(view.size)                           // допустимо: значение parcel в области контроля
}

fn dangle() {
    let parcel = Parcel(weight: 1, size: 2)
    let view = View(size: &parcel.size)
    consume(parcel: take parcel)               // память parcel покидает область контроля
    print(view.size)                           // ошибка: поле view.size указывает в ушедшую память
}
```

```mermaid
flowchart LR
    subgraph AC["область контроля: функция dangle"]
        view["view.size"]
        parcel["parcel (пуста после take)"]
    end
    C["consume(parcel:)"] --> S["слот: Parcel(weight: 1, size: 2)"]
    view -. "висячая ссылка в поле: ошибка" .-> S
```

## Выход из области контроля: обязательства

Если память выходит из области контроля, ссылка должна быть уничтожена, а свойство структуры обязано быть или
обнулено, либо заменено на другое значение. FLOW жёстко следит за этим требованием.

Опциональное поле `take` обнуляет само:

```efen
fn release(holder: mut Holder) {
    if let taken = take holder.spare {    // holder.spare получает null
        consume(parcel: take taken)
    }
}
```

Обязательное поле заменяют до выхода. Выход с пустым полем — ошибка, и сообщение предлагает оба исправления:

```efen
fn refill(holder: mut Holder) throws IOError {
    let previous = take holder.inner
    save(previous)               // ошибка: IOError выходит, holder.inner пусто
    holder.inner = makeCounter()
}
```

```text
error[flow.moved]: `holder.inner` is left moved when `refill` exits by `IOError`
help: give it a new value before the function exits
help: or state that it may stay empty on this exit: `ensures throws IOError ==> taken(holder.inner)`
```

## Циклы

Цикл ничего не меняет в принципах: FLOW обходит тело, пока знание о слотах не перестанет расти. От каждой точки
создания в цикле жив не больше чем один слот прошлых кругов; прежний уничтожается, когда на него больше никто не
указывает.

```efen
fn latest(fallback: read Counter) {
    var view = &read fallback.value
    var round = 0
    while round < 3 {
        let local = makeCounter()
        view = &read local.value    // view указывает в слот значения этого круга; слот прошлого круга уничтожается
        round += 1
    }
    print(view)                     // допустимо: слот последнего круга живёт до выхода из функции
}
```

```mermaid
flowchart LR
    c1["круг 1: слот local"] -. "view переходит на круг 2: уничтожен" .-> D1(["уничтожение"])
    c2["круг 2: слот local"] -. "view переходит на круг 3: уничтожен" .-> D2(["уничтожение"])
    view["view"] --> c3["круг 3: слот local"]
```

Право `mut` на `points` разрешает менять его структуру; элемент удаляет явный вызов `points.remove(at: i)`.
`take points[i]` и `take` привязки `for`, которая ссылается на элемент (`edit`, `mut`, `removing()`), — ошибки: `take` элемент не удаляет:

```efen
fn clean(points: mut Vector<Parcel>) {
    var i = 0
    while i < points.count {
        if points[i].weight < 0 {
            consume(parcel: points.remove(at: i))   // элемент удалён из points, следующие сдвинуты
        } else {
            i += 1
        }
    }
}
```

Обычный обход тоже допускает изменение структуры, если курсор после него не используется:

```efen
fn grow(points: mut Vector<Parcel>) {
    for parcel in points {
        if parcel.weight == 0 {
            points.append(Parcel(weight: 1, size: 1))   // элементы могут переехать
            break                                       // допустимо: обход дальше не идёт
        }
    }
}

fn growAll(points: mut Vector<Parcel>) {
    for parcel in points {
        points.append(Parcel(weight: parcel.weight, size: parcel.size))   // ошибка: следующий шаг обхода читает переехавшие элементы
    }
}
```

## Генераторы

Генератор держит свой источник в кадре (`holds read<items> generator yield Int`). Пока он жив, память источника не может выйти из области
контроля: перед таким событием, а также перед записью источника целиком, его `take` и `replace` и перед записью
целиком элемента, в который кадр может указывать ([generators.md](../generators.md)), FLOW уничтожает
приостановленный генератор, и его очистка выполняется там же; использование генератора после — ошибка.

```efen
generator walk(items: [Int]) yield Int {
    defer {
        print("walk done")
    }
    for item in items {
        yield item
    }
}

fn drain(items: own [Int]) {
    print(items.count)
}

fn main {
    var items = [5, 6]
    let walker = walk(items: items)
    for item in walker {
        break
    }
    drain(items: take items)     // сначала "walk done": генератор уничтожен до того, как items ушла
}
```

```mermaid
sequenceDiagram
    participant main
    participant walker as генератор walk
    participant drain
    main->>walker: walk(items: items), держит слот items
    main->>walker: шаг цикла, break: генератор приостановлен
    Note over main: take items: память уходит из области контроля
    main->>walker: уничтожение: defer печатает "walk done"
    main->>drain: drain(items: take items)
```

Использовать генератор после этого — ошибка:

```efen
fn reuse() {
    var items = [5, 6]
    let walker = walk(items: items)
    drain(items: take items)     // память items покидает область контроля, walker уничтожен
    for item in walker {         // ошибка: генератор уничтожен строкой выше
        print(item)
    }
}
```

## Вызов функции со ссылкой

Ссылку передают аргументом: функция получает слот, на который ссылка указывает, с правом своего параметра. Право
`edit` разрешает писать значения, но не меняет структуру, поэтому ссылка остаётся верной:

```efen
fn shift(parcel: edit Parcel) {
    parcel.weight = parcel.weight + 1
}

fn calls() {
    var points = [Parcel(weight: 1, size: 2), Parcel(weight: 3, size: 4)]
    let first = &points[0]
    shift(parcel: first)                          // функция пишет поля элемента через ссылку
    print(first.weight)                           // 2: ссылка верна, структура points не менялась
    points.append(Parcel(weight: 5, size: 6))     // изменение структуры: элементы могут переехать
    print(first.weight)                           // ошибка: ссылка first недействительна после append
}
```

```mermaid
sequenceDiagram
    participant calls
    participant shift
    Note over calls: first = &points[0]
    calls->>shift: shift(parcel: first), право edit
    shift-->>calls: поля изменены, структура цела: first верна
    Note over calls: points.append(...): элементы могут переехать
    Note over calls: first недействительна: чтение — ошибка
```

Функция может вернуть ссылку в память параметра. Источник пишется в типе результата, и вызывающий знает, чью память
держит ссылка. `&` стоит в сигнатуре, в теле и у вызова, результат которого сохраняют:

```efen
fn firstOf(list: edit [Parcel]) -> &edit<list[_]> Parcel {
    return &list[0]
}

fn rename() {
    var points = [Parcel(weight: 1, size: 2)]
    let head = &firstOf(list: points)
    head.weight = 10             // пишет в points[0]
    print(points[0].weight)      // 10
}
```

Правила для отдельных форм (`replace`, параметры, `out`, генераторы, классы, `layout`) выводятся из этих принципов и
собраны в [таблице правил доступа к памяти](memory-rules.md) и в статье о [владении](../types/ownership.md).

## Диагностика

Находки FLOW относятся к ядру компилятора с префиксом `flow.`; рядом стоят коды проверки состояний `typestate.`
([типы-состояния](../types/typestate.md#диагностика)), отметки метода `access.` и `readonly class` `readonly.`.
Находка бывает четырёх видов:

- **ошибка** — программа не компилируется;
- **предупреждение** — программа компилируется, а запись стоит исправить;
- **уведомление** — FLOW не доказал условие, и сгенерированный код проверяет его при выполнении;
- **доказательство** — FLOW доказал условие, и сгенерированный код его не проверяет.

### Ошибки

Значения и переменные:

- `flow.return` — путь функции с результатом доходит до её конца без `return`;
- `flow.uninit` — значение читается раньше, чем его получило;
- `flow.let-reassign` — `let` получает новое значение;
- `flow.let-field` — поле `let` меняется после конструктора;
- `flow.moved` — значение используется после того, как его перенесли;
- `flow.take` — `take` там, где значение взять нельзя: например, весь параметр `mut`;
- `flow.give` — функция переносит наружу значение, которым владеет вызывающий;
- `flow.whole` — часть, перенесённая из значения, не возвращена туда, где другой код читает значение целиком;
- `flow.read-only` — меняется значение, доступное только для чтения;
- `flow.right` — действие требует права, которого не даёт путь к его месту;
- `flow.immutable` — запись в замороженное значение ([неизменяемость](../immutability.md));
- `flow.construct` — `self` используется раньше, чем заданы все его поля;
- `flow.name-reuse` — локальная переменная или привязка берёт имя параметра своей функции;
- `flow.field-owns` — значение, которое держит другое место, отдано туда, где получатель им владеет: владельцев было
  бы двое; нужен `take` или `copy`;
- `flow.out-live` — слот аргумента `&out` может держать значение, владеющее памятью, а вызываемая функция заполнит
  слот, не уничтожив его.

Ссылки и заимствования:

- `flow.slot-left` — ссылка используется после того, как её значение покинуло слот;
- `flow.structure` — ссылка используется после того, как структура её памяти могла измениться;
- `flow.origin` — ссылка переживает значение, на которое указывает, или лежит не в том источнике, который назван;
- `flow.edit` — меняется структура памяти, удерживаемой с правом `edit`;
- `flow.cursor` — коллекция используется мимо курсора, который держит её, пока идёт цикл;
- `flow.one-writer` — область записана мимо живого пишущего держателя, который используется после этого;
- `flow.holder-broken` — строка `invariants` держателя о его источнике нарушена после записи источника;
- `flow.relation` — аргументы не соблюдают отношение, которое объявляют параметры вызываемой функции;
- `flow.overlap` — два пишущих диапазона, отданных одному вызову, доказанно делят слот;
- `flow.self-store` — значение держало бы ссылку в собственную память, которую изменение его структуры может
  освободить.

Замыкания и значения-функции:

- `flow.callable` — значение-функция не подходит к типу, как который его отдают, по виду или по держанию;
- `flow.capture` — замыкание касается памяти, которую держит вызов, получивший замыкание;
- `flow.escape` — замыкание покидает функцию и заимствует то, чего не называет тип его результата.

Сырая память и `layout`:

- `flow.cast` — память приводится к типу, который она доказанно не вмещает: размер или выравнивание не известны как
  достаточные, или два вида различаются формой;
- `flow.leak` — сырая память брошена, и после этого её никто не освобождает;
- `flow.condition` — условие не доказано там, где нужно: условие вида, где вид передают дальше, индекс области,
  размер, выравнивание или состояние `Pointer.Zeroed` у `Pointer`; или строка условия, которую FLOW не читает,
  когда на неё опирается безопасность памяти;
- `flow.tag` — поле, которое читает условие вида, записано там, где условия вида не сохраняются;
- `flow.taken` — место области вида достигнуто, пока его может держать выдача;
- `flow.count` — вид уходит с полем учёта, которое не равно числу его выдач и возвратов;
- `flow.out-of-bounds` — индекс области вне её числа элементов, которого область при выполнении не хранит;
- `flow.claim` — аргумент не подходит к параметру `claim`;
- `flow.cycle` — якорь записан в элемент, который может лежать в его собственном дереве: замкнулся бы цикл якорей;
- `flow.closed` — элемент уничтожен, пока поле его `layout` ещё может его называть.

Условия и прочее:

- `flow.field-lent` — поле со своим условием отдано на запись туда, где проверка условия эту запись не видит;
- `flow.generator` — генератор используется в состоянии, которое этого не допускает;
- `flow.assert` — вызов в условии `assert` меняет то, что ему отдали;
- `flow.defer` — корневое исключение пакета может выйти из тела `defer` мимо своего обработчика;
- `flow.limit` — FLOW не смог проверить функцию;
- `flow.unproved` — FLOW пока не доказывает функцию (временное имя);
- `readonly.hidden-place` — внешний метод `readonly class` отдаёт место в скрытом состоянии;
- `readonly.outside-write` — метод `read fn` у `readonly class` пишет `self` вне скрытого состояния;
- `access.write-without-mark` — метод без отметки доступа, то есть `read fn`, пишет `self`.

### Предупреждения

- `flow.wide-manifest` — параметр объявляет право шире, чем нужно телу функции;
- `flow.trusted-unreachable` — доверенная строка (`assume`) противоречит тому, что известно в этой точке, и код
  после неё считается недостижимым;
- `flow.claim` — `claim` написан у аргумента параметра, который ничего не забирает.

### Уведомления

- `flow.requires` — условие `requires` вызываемой функции не доказано у вызова;
- `flow.ensures` — условие `ensures` функции не доказано на её выходе или у `yield`;
- `flow.field-condition` — значение, которое пишут в поле, не доказано удовлетворяющим условию поля;
- `flow.refinement` — значение уточнённого типа не доказано удовлетворяющим условию типа;
- `flow.invariant` — условие `invariant` или `decreases` цикла не доказано на входе в цикл или в конце шага;
- `flow.result-alignment` — память, которую возвращают, не доказана выровненной так, как требует результат;
- `flow.arguments-tested` — два аргумента вызова могут делить память: программа сравнивает их адреса перед вызовом и
  бросает `OverlapError`;
- `flow.same-object` — два указателя на объект подсчитываемого класса могут указывать на один объект: программа
  сравнивает их перед изменением и бросает `OverlapError`;
- `flow.holder-line` — строка `invariants` держателя о его источнике не доказана после записи источника;
- `flow.chain` — цепочка, которую функция получила целой, может здесь не доходить до конца;
- `flow.unread-condition` — строку условия FLOW не читает; где её можно проверить, она проверяется при выполнении.

### Доказательства

- `flow.in-bounds` — индекс или диапазон лежит внутри коллекции;
- `flow.no-overflow` — целочисленная операция даёт значение, которое вмещает её тип;
- `flow.nonzero` — делитель не равен нулю;
- `flow.nonnull` — извлекаемое опциональное значение не `null`;
- `flow.requires-holds` — условия `requires` вызываемой функции выполнены у вызова;
- `flow.ensures-holds` — условия `ensures` функции выполнены на всех её выходах;
- `flow.field-holds` — значение, которое пишут в поле, удовлетворяет условию поля;
- `flow.refinement-holds` — значение удовлетворяет условию своего уточнённого типа;
- `flow.invariant-holds` — условие цикла выполнено там, где его проверяют;
- `flow.alignment-holds` — возвращаемая память выровнена так, как требует результат;
- `flow.arguments-apart` — ни один аргумент вызова не делит память с пишущим;
- `flow.objects-apart` — объект, который меняют, не встречает ссылок через другие указатели;
- `flow.stable` — заголовок коллекции, прочитанный в цикле, тот же, с которым цикл начался: код читает его один раз
  перед циклом.
