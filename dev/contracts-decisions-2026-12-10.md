# Проверка спецификации Efen под контракты (P7.12), 2026-12-10

Пути относительно efen/docs/efen. Источник — пять читателей по темам; ключевые места я сверил сам
(classes.md:55-63, 170-180; conditions.md:850-866; ownership.md:1490-1498; immutability.md:185-192;
коммит def8e65). Остальное — по их отчётам с цитатами, до записи контракта каждое место перепроверю.

## А. Решено, но текст не догнан (правка, а не вопрос)

1. Коммит def8e65 «что меняет вызов — пишет прототип» правил только memory-rules.md и access-regions.md.
   Против него остались: conditions.md:858-864 (сводка из тела, экспорт выведенных сводок `layout`),
   context-and-effects.md:501 («права выводятся из тела»), ownership.md:1211 («компилятор выводит в сводку…
   может ли она изменить структуру»), functions.md:444-447 (параметр-сток узнаётся по телу),
   lang-roles.md:80 и dictionaries.md:144-146 (право `insert` словаря «следует из тела»).
2. Массив: lang/arrays.efen (класс в контракте) и lang/array_layout.efen (структура `layout`) — два объявления;
   lang-roles.md:53-61 выбрал второе. dictionaries.md:161 «как у `[T]`» устарело.
3. `clean`-область (disposable.md:52, memory.md:6) нигде не определена.
4. Мелочи: `count` / `count()` / `length()` (collections.md:961, strings.md:204); `remove(at:)` / `remove(index:)`;
   `use` включает стратегию в примере strategies.md:663 против правила :323; `where` в is.md:147 при «слова `where`
   нет» (generics.md:1393); TypeContract с видами `Service, Context` (built-in-contracts.md:14-32).

## Б. Противоречия

Классы и уничтожение
1. Наследник может добавить `Destructible` и явный деструктор (classes.md:59, disposable.md:180), а
   `ImplicitlyDestroyable` читается по объявлению класса (disposable.md:233): `own Base` уничтожается неявно, а
   динамический наследник неявно не уничтожаем.
2. Порядок: `deinit, dispose` наследника, затем базы (disposable.md:53-56) против «`Disposable` — этап после
   пользовательского деструктора» (disposable.md:163).
3. Явный деструктор на пути исключения вызывает компилятор (disposable.md:197), но правило 11 (throws.md:302-306)
   не делает его `nofail`.
4. `release` — `mut fn`, а `mut` не может кончить `self` (contracts.md:235-240); «возрождение» (memory.md:139)
   против ошибки на нуле (memory.md:252).
5. ArcCounter — рантайм (classes.md:643, built-in-contracts.md:39) или std (memory.md:221, lang-roles.md:26).
6. Заимствования внутрь объекта со счётчиком: «проверяет как любые» (memory-rules.md:100) против «не бывает»
   (classes.md:648).
7. `thread var` с неуничтожаемым значением: ошибка (classes.md:518) против «пока не ошибка» (disposable.md:251).
8. «Компилятор в класс ничего не добавляет» (contracts.md:710) против «аспект класса строит уничтожение и
   диспетчеризацию» (aspects/compile-time/class.md:78-82).

Стратегии
9. `allow strategies` не наследуется (strategies.md:159), а стратегия базы действует на наследника (:372).
10. Статическое требование наследник «обязан реализовать заново» (contracts.md:289) против наследуемого
    соответствия (strategies.md:372-381).
11. Конфликт стратегий — у вызова (strategies.md:309) или при формировании области (:361).
12. Строка `for T` в контракте используется (built-in-contracts.md:105) и нигде не определена.
13. Реализация добавляет `throws`, которого нет в контракте (`Coerce` против `OptionalOrThrow`, strategies.md:43,
    435); правила вариантности нет.

Массивы и словари
14. `edit fn at` по новому правилу может переписать всё значение: после `v[i] = x` факт о `count` теряется
    (parts.md:287), и доказательства границ цикла рушатся. «Не пишет» не решено (immutability.md:190).
15. Граница индекса — правило по имени `Indexable` (indexing.efen:6), а не `requires` контракта.
16. Словарь: в std (lang-roles.md:26, 46), тип рантайма с поверхностью в `lang::` (:50, 63).
17. Нет контрактов `KeyRemovable`, вставки и удаления по индексу, `Hashable`, `Equatable`; `Appendable` и прочие —
    только в lang-roles, в файлах `lang::` их нет.

Замыкания и опционал
18. Вид замыкания при записи внешней переменной: `mut` (function-type.md:77, closure.md:652) или `read` с
    `holds mut<sum>` (closure.md:827, function-type.md:321).
19. `take` из опционального захвата: вид `own` (closure.md:653) или `mut` с записью `null` (ownership.md:643).
20. Копия замыкания: по полям (closure.md:728) или `ClosureCopying` (:736).
21. Вызов: переход по `code` (closure.md:713), код рантайма (lang-roles.md:279), `f.call` (:276). У `Callable<F>`
    нет объявления.
22. Держание зависит от места хранения (closure.md:1298) против «держание читает текущее значение»
    (function-type.md:302).
23. `OptionalOrThrow.coerce(value: own T?)` при чтении `d[k]` псевдонимом (dictionaries.md:107-117).
24. `Option<T>` — псевдоним (variant.md:163) или тип с `type Option<File>` (optional.md:770).
25. Слова `wraps` в спецификации нет вовсе: то, что FLOW под ним хардкодит, не описано.

Общее
26. `read` значит «не меняет» (conditions.md:94), но `read`-методы `readonly class` и `retain` пишут скрытое
    (immutability.md:213, 309).
27. `&x` под `edit` — `edit` (ownership.md:1057) или `mut` над значением места (:1087).

## В. Чего нет в языке контрактов

- Статического метода уничтожения: `Destructible`, `OpenClass`, `ImplicitlyDestroyable` пусты, `Disposable` не
  объявлен.
- Подсчёта владельцев по сигнатуре: `retain` не возвращает владельца, `release` не может кончить значение.
- Контракта описателя класса.
- Пометки «метод ничего не пишет, но отдаёт право» (`at`, `count`, `next`).
- Пометок «какие ссылки в множество кончает» (`append`, `remove`, `drain`) и «различные индексы — различные места».
- Контрактов `Callable<F>`, опционала (развернуть, обернуть, `take`), генератора.
- Записи вычисляемых соответствий (`ImplicitlyDestroyable`, `Freezable`) правилом контракта, а не списком
  абстракций.

## Г. Вопросы к Эдмонду (по одному, по порядку)

Классы: 1) наследник не ослабляет уничтожение базы; 2) `retain`/`release` статическими с `own`; 3) порядок
`deinit`/`dispose`; 4) явный деструктор на пути исключения; 5) ArcCounter: рантайм или std; 6) заимствования внутрь
объекта со счётчиком.
Язык контрактов: 7) пометка «не пишет»; 8) смысл `for T` и ключ выбора статического метода; 9) вариантность
`throws`/`requires`/`ensures`; 10) вычисляемые соответствия правилом.
Массивы и словари: 11) граница — `requires`; 12) где словарь; 13) недостающие контракты и метки.
Замыкания и опционал: 14) вид при записи внешней переменной; 15) `Callable<F>` объявлен в `lang::`; 16) опционал —
тип с контрактом; 17) `wraps`.

## Д. Решения Эдмонда (2026-12-10)

1. У каждого класса есть деструктор: написанный или построенный компилятором; для FLOW это один вызов по контракту.
   Компилятор строит его, если может (все поля уничтожаются неявно). Не может (поле только с явным деструктором) —
   класс пишет свой деструктор, расходующий поле, или его деструктор явный. Наследник базы с неявным деструктором
   обязан иметь неявный (написанный или построенный); иначе ошибка в объявлении наследника.
2. retain/release — статические методы (лучше в стратегии), принимают self. retain(value: read Self) -> own Self,
   release(value: own Self) nofail. Запись скрытого счётчика при read: не скрытое поле, а приведение `as`, которое
   приводит и доступ (read -> edit); FLOW разрешит такое приведение для скрытой части в функциях определённого
   контракта. ОТКРЫТО: продумать позже.
3. Disposable — контракт lang:: `contract Disposable { mut fn dispose nofail }`. Порядок у класса: сперва все
   пользовательские деструкторы, потом внутренние (Эдмонд). У структуры dispose один.
   ОТКРЫТО: пишет ли класс Disposable («внутренняя логика, к наследованию неприменима» — Эдмонд думает).
4. Деструктор бросает на раскрутке — вердикт Мудреца: исключение явного деструктора складывается с летящим по
   правилу 5 (как из defer): младшее в suppressed, раскрутка идёт. После тела — план, dispose, deallocate (nofail):
   объект кончается целиком. На раскрутке зовётся только безусловная явная роль; условная — нет.
   destroy: `static fn destroy(value: own T) throws E`, E — сводка роли; у ImplicitlyDestroyable E пусто.
   К Эдмонду: может ли бросать неявный деструктор (Мудрец: нет); какая роль на раскрутке при нескольких
   безусловных explicit (ровно одна или пометка unwind).
5. ArcCounter — std (P7.8); classes.md:643, built-in-contracts.md:39 — старый текст.
6. Заимствований внутрь объекта со счётчиком нет (classes.md:646-649); фразу memory-rules.md:100 убрать.
7. «Не пишет» — пометкой пути из def8e65, без нового слова: `edit<self[index]> fn at(index:) -> &edit<self[index]> Item`;
   count — read; next итератора так же.
8. `for T` — Критик+Мудрец: ключ — параметр-тип контракта, не параметр-значение (allocate без значения T).
   Правило: «`for P` отождествляет P с целью стратегии; P и Self — один тип; без строки цель — Self. Вызов
   `C<X,…>.f(…)`; стратегию ищут для X по статическому типу, значения и право не участвуют. Контракт представления
   (Destroy, ArcClass, AllocatorType) выбирается один раз у корня иерархии, наследники берут тот же, выбор входит в
   идентичность типа» (иначе пакет A выделил одной кучей, пакет B освобождает другой).
   К Эдмонду: for или Self; кто выбирает контракт представления (provide пакета или владелец/корень); retain/release
   из ArcOperations в ArcClass; формы As по праву.
9. Реализация контракта: повторяет контракт, requires может быть слабее. Исключения и эффекты ограничивают только
   написанные в контракте nothrows/nofail/throws only/without/in/isolated; иначе вызывающий видит сводку выбранной
   стратегии. destroy без throws: `static fn destroy(value: own T)`. Противоречие 13 (Coerce/OptionalOrThrow) снято.
10. ImplicitlyDestroyable — контракт с содержанием, отдельного Destroy нет:
    `contract ImplicitlyDestroyable { static fn destroy(value: own Self) }`. Соответствие — через стратегию
    (ClassDescriptor для открытой иерархии; явно записанная стратегия по полям из рантайма для остальных). Тип с
    явным деструктором не соответствует; его явный деструктор — обычный own-метод. FLOW в конце значения — вызов
    ImplicitlyDestroyable.destroy; нет соответствия — значение обязано быть израсходовано.
11. Indexable: граница в контракте, не правило по имени:
    `Access<self[index]> fn at(index: Index) -> &Access<self[index]> Item nothrows
         ensures throws BoundsError ==> !(0 <= index && index < count)`.
    Для индекса не Int — предикат контракта (`read fn contains(index: Index) -> Bool`). То же для slice
    (`!(0 <= start <= end <= count)`), swapAt. Убрать правило из indexing.efen:6 и lang-roles.md:77-78.
12. Словарь — в runtime, там же, где Array и прочие (не std). Контракты (KeyIndexable, KeyInsertable, KeyRemovable,
    Hashable, Equatable) — lang::. Исправить lang-roles.md:26,46 (std), dictionaries.md:161.
13. Удаление по индексу — `remove(at:)`; примеры array-contracts.efen:14, dynamic-array.efen:105 поправить.
14. Тип литерала замыкания (вид, holds, права) достраивает FLOW по телу — не фронтенд, не ядро (Эдмонд). Вопрос
    mut vs read+holds передан координатору FLOW.
15. Callable<F> — объявить в lang::: `contract Callable<F: FunctionType> { F.kind fn call(...arguments: F.arguments) -> F.result F.effects }`.
    Стратегии call для Closure и Function<F> — runtime. Вызов f(a,b) всегда Callable<F>.call.
16. `T?`, `[T]`, `[K: V]` — встроенный синтаксический сахар компилятора для Optional<T>, Array<T>, Dictionary<K,V>;
    обычным образом (alias) не определить: убрать `alias Option<T> = T?` (variant.md:163), `type Option<File>`
    (optional.md:770) — на Optional. Optional<T>: контракты операций (take, развернуть, обернуть) — lang::, тип и
    стратегии — runtime; FLOW видит вызовы.
17. wraps (src/flow/declarations.hpp:173) не нужен: источник внутри Optional<T>/Array<T> — обычная подстановка
    параметра типа T (Walker<Src: c>? = Optional<Walker<Src: c>>). Передать координатору.
18. Выбор стратегии уничтожения/счётчика/описателя — готовое правило «реализация извне» (contracts.md:733-745):
    use у корня > provide программы/пространства/глобальной > default > @default; один выбор на контракт в программе.
    ImplicitlyDestroyable объявить с `allow implementations from runtime, std`. Аллокатор — правило корня
    (allocator.md:283). Вопрос снят.
19. Неявный деструктор — nofail; деструктор, которому нужно бросать, — явный, тип тогда не ImplicitlyDestroyable.
    Значит ImplicitlyDestroyable.destroy — nofail: `static fn destroy(value: own Self) nofail`.
20. У класса ровно один деструктор, без параметров, неявный или явный; на раскрутке вызывается он. Прочие способы
    закрыть объект (sqlite3_close условный, pthread_join(value:)) — обычные own fn, не деструкторы. Несколько
    @destructor (disposable.md:173-178) убрать.
21. Пробел в документации: определить строку `for P` в contracts.md (цель стратегии по умолчанию Self; `for P` —
    цель-параметр, P и Self один тип). Синтаксис не меняется.
22. Freezable — контракт-обещание без метода: тип не пишет ничего скрытого (каждый read-метод ничего не пишет,
    чтение не меняет счётчик/кэш); условие проверяется у стратегии/типа. Метода freeze нет (заморозка кода не выполняет).
23. lang:: Equatable { read fn equals(other: read Self) -> Bool nothrows }; Hashable: Equatable { read fn hash -> Int
    nothrows; invariants forall a,b: a.equals(b) ==> a.hash()==b.hash() }. != — отрицание equals.
24. Отдельного контракта описателя нет. OpenClass — без методов; аспект ClassDescriptor реализует для иерархии
    ImplicitlyDestroyable, ClassOf, Is, As. FLOW знает о классе только отношение методов базы и наследника
    (переопределение сохраняет сигнатуру базы) — это Эдмонд признал нужным.
25. Коллекции: мелкие контракты по одной возможности (Indexable, Sliceable, Swappable, Appendable, Reservable,
    RoomAppendable, KeyIndexable, KeyInsertable, KeyRemovable, + удаление/вставка по индексу), тип собирает набор
    (Array — Indexable/Sliceable/Swappable; Vector + рост; словарь — ключевые). Каждый изменяющий метод — с пометкой
    пути (RoomAppendable.append: edit<self.count, self[count]>; Appendable.append: mut). FLOW — только контракт вызова.
26. Генератор (Критик+Мудрец): мой Generator<Item>{next -> own Item?} отклонён (дубль ValueIterator, теряет итог,
    resume, ссылки). Вердикт:
    contract Generator<Yielded, Resumed, Completed> {
        mut fn next(value: own Resumed) -> own GeneratorStep<Yielded, Completed>
        mut fn takeResult -> own Completed }
    Шаг — next по сигнатуре и holds (holds литерала выводит FLOW). Уничтожение — ImplicitlyDestroyable.destroy стратегии,
    выполняет живые defer, nofail; генератор соответствует, только если очистка у каждого yield nofail, иначе явный
    own fn close() throws E. start() — сахар первого next. Курсор iterator() — ValueIterator/Iterator; сам генератор
    их не соблюдает. ownership.md:824, flow-algorithm.md:358 переписать на «держатель»/«вызов destroy».
    К Эдмонду: start без resume (ошибка или один next); GeneratorStep.value ссылкой; противоречие «исключения из
    стратегии» vs generators.md:558-560 («next без throws в контракте запрещает бросающий курсор»); эффекты у
    неявного destroy; инвариант Iterable Src: self[_] для курсора.
27. OptionalOrThrow — две стратегии через ограничение параметра: <T: ImplicitlyCopyable> coerce(read T?) -> T (копия);
    <T> Coerce<read T?> coerce(read T?) -> read<value!> T (псевдоним). Throws NullUnwrapError.
28. Исключения — правило везде (функции, контракты, интерфейсы): без описания — что угодно; ограничивают только
    nothrows, nofail, throws only E. generators.md:558-560 («контракт без throws запрещает бросающий курсор»)
    неверно — исправить. Обобщённый/стёртый код видит «может бросить что угодно».
29. Генератор — два контракта, язык не меняется:
    Generator<Yielded, Completed> { mut fn next -> own GeneratorStep<Y,C>; mut fn takeResult -> own Completed }
    ResumableGenerator<Yielded, Resumed, Completed> { mut fn start -> own Step; mut fn next(value: own Resumed) -> own Step;
    mut fn takeResult -> own Completed }. Ошибка «start() без resume» остаётся.
30. Генератор соблюдает Iterable под mut: `for x in mut g` (без mut — ошибка). Курсор — ValueIterator (значения) или
    Iterator<Src: self[_]> (ссылки); `set Elements` генератора = то, что он держит (выводит FLOW, как holds).
    Iterable не меняется. Убрать generators.md:552 «генератор контрактов обхода не соблюдает»; поправить примеры
    `for x in g` -> `for x in mut g`.
30a. ПОПРАВКА к 30: состояние генератора (кадр, позиция) ≠ его элементы. `for x in g` — read (элементы читаются),
     `for x in edit g` — edit-ссылки в items. Продвижение кадра — запись скрытого состояния, тем же механизмом, что
     счётчик ArcClass (решение 2, открыто: приведение as с правом). Не `for x in mut g`.
31. thread var требует ImplicitlyDestroyable: значение с явным деструктором (@destructor(explicit)) в thread var —
    ошибка (при завершении потока вызвать негде). disposable.md:251-254 «пока не ошибка» убрать; classes.md:518 верен.
32. (Мудрец, ждёт Эдмонда) Контракт всей иерархии: `hierarchy contract Disposable { mut fn dispose nofail }`.
    Соблюдает только корень; conforms у наследника — ошибка; наследник несоблюдающего корня получить не может;
    реализация извне выбирается у корня; требования экземпляра наследник переопределяет (dispose фактического класса
    динамически), статические реализует заново. (a): ArcClass, OpenClass, AllocatorType, Disposable, ThreadBound,
    FixedSize, ImplicitlyDestroyable?; (b): Equatable, Hashable, Iterable, Indexable, Cloneable вне ARC,
    Constructible, Destructible. Вопросы: модификатор или строка в теле; allow implementations ⇒ hierarchy?;
    ImplicitlyDestroyable в (a)/(b); Freezable у открытого класса; интерфейс требует контракт иерархии?; нужен ли
    Destructible при одном деструкторе.
33. (Агент по представлениям, ждёт Эдмонда) «Представление» в Efen — физическое хранение, прав нет; ни одно `as`
    не поднимает read до edit/mut (кроме `as own` от anchor/claim в layout). Предложение — «скрытая проекция»:
    `private hidden projection Counter for Self { var refCount }`, `(value as Counter).refCount += 1`; правила у
    объявления: поля только private скрытые; as пишет модуль/аспект владельца; значение проекции не выходит и не
    хранится; ссылка в скрытое поле не возвращается; без повторного входа. Тип со скрытой проекцией не Freezable,
    ThreadBound (если поля не shared). FLOW видит только сигнатуру. Генератор — НЕ этот случай: позиция наблюдаема,
    шаг остаётся mut (против 30a!). Вопросы: слово (hidden projection / part hidden); edit или mut; откуда own Self из
    read в retain (примитив lang?); наблюдаемость isUnique; атомарность; генератор mut.
34. Генератор и for (Эдмонд, окончательно; заменяет 30/30a и вопрос 1 Мудреца): генератор возвращает итератор;
    итератор — mut-объект (его next — mut). Право в заголовке for говорит только о том, что генератор захватывает
    (его элементы/holds): `for x in read g` — read на захваченное. Позицию обход держит исключительно на время цикла:
    второй обход того же генератора внутри — ошибка. Так же, как у коллекции: право заголовка — на коллекцию,
    mut — на итератор.
35. Контракт всей иерархии — атрибут `@family` у объявления контракта (Эдмонд выбрал имя):
    `@family contract Disposable { mut fn dispose nofail }`. Соблюдает только корень иерархии (класс, open variant,
    open enum), действует на всех наследников; conforms у наследника — ошибка; наследник переопределяет методы,
    вызов к фактическому классу. Остальные контракты наследник добавляет сам. Кандидаты: Disposable, ArcClass,
    OpenClass, AllocatorType, ThreadBound. (`family` занято и как тег видимости — отметить в тексте, что это разное.)
36. `own parts Self` (предложение Мудреца) ОТКЛОНЕНО. Действует правило спеки: объект, не ставший целым, —
    пользовательский деструктор не вызывается; кончается записанными полями (disposable.md:59-62). Запись деструктора
    как в спеке.
37. (Эдмонд) Исключение: особый пользовательский деструктор, принимающий не self, а проекцию self. У каждого класса
    неявно есть проекция, где любое поле может быть не инициализировано; доступ к полю — только после специальной
    функции-проверки «поле инициализировано». Если класс определил деструктор с такой проекцией, он вызывается и для
    объекта, не ставшего целым. Безопасен: к полям нельзя без проверки. (Имя проекции и проверки — уточнить.)
    Имя проекции — `Self.Uninit` (Эдмонд); проверка — `written(self.поле)` (слово уже есть в языке, подтвердить).
    Пример: `@destructor fn deinit(self: mut Self.Uninit) { if written(self.log) { (take self.log).shut() } }`.
    ПОПРАВКА имён (Эдмонд): две проекции — `Self.Uninit` (ничего не инициализировано) и `Self.Partial` (неизвестно,
    что инициализировано); деструктор особого вида принимает `Self.Partial`. Проверка — вопрос к компилятору
    (специализация деструктора по набору записанных полей, без маски в рантайме); имя с `is` — уточняется.
    ИТОГ имён: `Self.Uninit`, `Self.Partial` (не Raw — занято сырой памятью); проверка `self.поле is Initialized`
    (принято «ок» вместе с Partial — подтвердить при записи).
38. Скрытая проекция (Д.33) принята, право — edit. `private hidden projection Counter for Self { var refCount }`,
    `(value as Counter).refCount += 1`; правила объявления из Д.33.
39. Unwindable ОТКЛОНЁН. Явный деструктор компилятор НЕ вызывает и на пути исключения: значение с явным деструктором,
    которое на ребре исключения не закрыто, — ошибка FLOW. Программа пишет `defer (take f).close()` после `let f`;
    defer выполняется и при исключении. Убрать disposable.md:197 («на пути исключения его вызывает компилятор»);
    поправить решение 20 (на раскрутке зовётся только неявный деструктор) и 4 (исключение явного деструктора на
    раскрутке — это исключение из defer, правило 5 throws.md, уже есть).
40. ПОПРАВКА к 2: `static fn retain(value: read Self)` — только счётчик +1, ничего не возвращает;
    `static fn release(value: own Self)` — счётчик −1, на нуле деструктор и память. `let b = a` = копия указателя +
    retain(a). Предложение Мудреца own<value> снято.
41. ПОПРАВКА к 27: одна стратегия OptionalOrThrow — псевдоним: `static fn coerce(value: read T?) -> read<value!> T
    throws MissingOptionalError`; копию для копируемых даёт общее правило при связывании. Имя исключения —
    MissingOptionalError (P7.8), не NullUnwrapError. (Встроенный выбор не сравнивает «специализацию» —
    strategies.md:420-422; порядок задаётся Resolve<Contract>.)
42. Optional<T>: `read fn hasValue -> Bool nothrows`; `read fn unwrap -> &read<self.value> T throws only
    MissingOptionalError ensures throws MissingOptionalError <==> !hasValue()`. x != null = hasValue, x! = unwrap,
    if let = hasValue + unwrap. Сужение — обычный факт над термом. (+ take/обернуть — из 16.)
43. Indexable.at: `throws only BoundsError` вместо nothrows (ensures throws E требует E в списке, ownership.md:570);
    условие через метод контракта `contains(index)`.
44. ПОПРАВКА к 18: ImplicitlyDestroyable — обычный контракт, стратегия у каждого типа (как Hashable), без
    allow implementations. Для открытой иерархии стратегия обращается к ClassDescriptor (выбран механизмом
    «реализация извне» вместе с OpenClass). Нет стратегии — не ошибка: значение обязано быть израсходовано.
    Механизм «реализация извне» (один выбор на программу, use у корня) — только для меняющих раскладку: ArcClass,
    OpenClass, аллокатор.

## Е. Открытые вопросы — решения (2026-12-10, вечер)

45. Disposable у класса: `@family`, `conforms Disposable` пишет только корень; наследник может переопределить `dispose`;
    уничтожение вызывает один `dispose` фактического класса (не цепочку по уровням). Порядок: все пользовательские
    деструкторы (от наследника к базе), затем этот один `dispose`, затем поля, затем память.
46. Thread: деструктор без параметров — результат никому не нужен (вызов pthread_join с value: null);
    кому нужен результат — обычный own-метод `pthread_join(value:)`. Деструктор явный (поток обязан быть дождан).
47. readonly class — на скрытой проекции (как счётчик): метод `read` для вызывающего, запись кэша — `self as Cache`
    в теле; модель «метка + настоящая сводка» уходит. Скрытая проекция — общий механизм языка (Эдмонд: «применять
    очень много где»). При записи проверить: замена владеющего опционального поля под edit проекции.
48. (открыто, ждёт Критика+Мудреца) sink-параметр → контракт Emplaceable { mut fn prepare -> &out<self[count]> Item;
    edit<self.count> fn commit }; компилятор переводит append в prepare/строить на месте/commit по контракту.
    Эдмонд: перестановка операций ради оптимизации допустима, но язык обязан сказать это явно и с чёткими условиями,
    когда и как она происходит. Термин без русского аналога пишется по-английски («sink-параметр»).
49. Выведенные из тела постусловия непубличных функций остаются — только как дополнительные факты для доказательств,
    не как то, что вызов меняет (conditions.md:858-864).
50. Права на пути контекста пишутся всегда, как у параметра; `in Env` без права — `read`. Тело, пишущее путь контекста
    без `in edit/mut …`, — ошибка. Режим «права выведены из тела» убрать (context-and-effects.md:500-510). Язык
    каноничен (Эдмонд).
48a. Критик+Мудрец по Emplaceable: `-> &out` не существует (ownership.md:618, 600-603), отдельный commit небезопасен,
     замена вызова append на prepare/commit — правило по имени. Вердикт Мудреца: `contract Growable<Item> :
     RoomAppendable<Item> { mut fn grow nothrows ensures capacity > count && count == previous(count) }`; роль commit
     играет edit-член RoomAppendable.append. Перестановка только у оператора `v[] = x` (и `d[k] = x` с KeyGrowable)
     при Growable и праве mut: объект, grow, x (строится в self[count]), edit append; только если requires count <
     capacity доказан по ensures grow и прототипам внутри x (x не доходит до v правом mut/edit/take, нет await); иначе
     обычный порядок. Последствия явно: grow бросил — x не вычисляется; x бросил — count прежний, capacity могла
     вырасти. «Переставлять всегда» — отклонено (размер может зависеть от аргумента; Rust убрал placement). Ждёт
     Эдмонда: имена (Growable/grow), прямой v.append(x) не переставлять, откат молча, grow у списка (запасной узел),
     KeyGrowable, collections.md:518 условие 4 → ensures.
48b. ПРИНЯТО (Эдмонд): Growable с условиями Мудреца (48a); sink-параметр «по телу» убрать (functions.md:444-453),
     operators.md:426 и lang-roles.md:98 согласовать. Подвопросы 48a — по рекомендациям Мудреца, если Эдмонд не
     скажет иначе.
51. Coerce получает параметр права: `contract Coerce<Access Source> { static fn coerce(value: Access Source) ->
    Access<value> Self }`; право задаёт стратегия, выбор — обычный. OptionalOrThrow соблюдает Coerce<read T?>.
52. Optional.unwrap — с параметром права: `Access<self.value> fn unwrap -> &Access<self.value> T throws only
    MissingOptionalError ensures throws MissingOptionalError <==> !hasValue()`; `o!.name = "b"` под edit o — запись.
53. Генератор с бросающей очисткой — как любой тип с явным деструктором: его явный деструктор `close()` (выполняет
    живые defer), программист обязан закрыть его, например `defer (take g).close()`. Проблемы нет — только назвать
    метод в контрактах генератора.
54. (принято предварительно, «потом будем думать ещё») Локальная переменная, чей деструктор может бросить, кончается
    в конце области неявно; исключение идёт из этой точки, как из defer (правило 5). В остальных местах (поле,
    элемент коллекции, thread var, static var, объект со счётчиком) такой тип запрещён — там ответить некому.
    Генератор с бросающим defer в обычном for работает без ручного close. Уточняет 19 и 53.
55. Порядок вызовов генератора — typestate, не метод-проверка: в контракте блок `state Run { initial Suspended;
    Completed; Drained }` (у ResumableGenerator — NotStarted перед start), `requires self is Run.…`, `ensures match
    result {...}`. Блок `state` разрешён в контракте; кто реализует контракт, обязан реализовать его состояния
    (typestate.md:495 закрыть).
56. `lang::typeOf(e)` в Is/As/ClassOf — определить как общий терм «случай значения», один для классов, вариантов и
    enum (FLOW знает случаи, не классы). Второго имени нет.
57. Правило текста: термин без устойчивого русского аналога пишется по-английски (напр. «sink-параметр»).
58. ПОПРАВКА к 50 (Эдмонд): контексты выводятся компилятором, как эффекты. Функция без `in` для контекста — компилятор
    выводит из тела контекст и право и добавляет в сводку; вызывающий видит выведенное. Написанное `in` — предел;
    `in Env` без права — только чтение; запись сверх написанного — ошибка. Одинаково для всех контекстов, в т.ч.
    контекста потока/процесса.
59. 54 ОТМЕНЕНО (Эдмонд): деструктор, который может бросить, — явный; не закрыт через defer (или явным вызовом на
    каждом пути) — ошибка компиляции «деструктор бросает исключение, а defer не использован». Действуют 19 и 39.
    Генератор с бросающей очисткой закрывают так же: `defer (take g).close()`.
