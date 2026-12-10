# Поддержка объектов

[Runtime языка Efen](README.md) · [Встроенные контракты](built-in-contracts.md)

Контракт задаёт требования к операциям; хранимые поля объекта он не объявляет (поля `layout` контракта —
[модель поведения](../models.md#модели-контрактов-и-интерфейсов): в байтах их нет). Поле, которое нужно его
функциям, в тип добавляет аспект — [реализация извне](../contracts.md#реализация-извне): интерфейс не владеет памятью полей
([интерфейсы](../interfaces.md)). Например, корень иерархии со счётчиком пишет пустой контракт `ArcClass`, а поле
`refCount` и функции над ним даёт аспект. Классы со счётчиком — пакет std, не рантайм
([роли lang, рантайма и std](lang-roles.md)); следующий код показывает идею, а не утверждённую сигнатуру std:

```efen
@family
contract ArcClass {             // пишет корень иерархии: conforms ArcClass
    allow implementations from std
}

contract ArcOperations {        // реализует аспект; вызовы расставляет компилятор
    static fn retain(value: read Self)
    static fn release(value: own Self) nofail
}

@default
aspect ArcCounter {
    implements ArcClass
    conforms ClassDefinitionHandler, ArcOperations

    private var refCount: UInt
    private hidden projection Counter for Self { var refCount }

    static fn retain(value: read Self) {
        (value as Counter).refCount += 1
    }

    static fn release(value: own Self) nofail {
        // счётчик − 1; на нуле — деструктор и память
    }
}
```

Требований у `ArcClass` нет, поэтому класс ему соответствует без своих методов. `ArcClass` — контракт `@family`:
его пишет корень, наследники получают счётчик от корня ([`@family`](built-in-contracts.md#family)). `retain` и
`release` (контракт `ArcOperations`) — статические методы аспекта, а вызовы расставляет компилятор; программа их не
пишет и не вызывает. `retain` только увеличивает счётчик и ничего не возвращает: `let b = a` у объекта со счётчиком —
копия указателя и `retain(a)`. `release` уменьшает счётчик; на нуле он вызывает деструктор и возвращает память.
Объект `retain` получает с правом `read`, а счётчик пишет через скрытую проекцию `Counter`
([скрытая проекция](../types/projection.md#скрытая-проекция)). Соответствие `Cloneable` классу тоже даёт аспект:
`clone x` увеличивает счётчик ([подсчёт ссылок](../memory.md#подсчет-ссылок)).

## Служебные вызовы и построение класса

Методы `ArcOperations` вызывает только компилятор. Эти вызовы не добавляют
эффекта функциям программы. Аспект участвует в построении класса как
`ClassDefinitionHandler` один раз, у корня иерархии
([план построения](../aspects/compile-time/class.md#план-построения)).

Корень открытой иерархии объявляет `conforms OpenClass`. Описатель класса,
необходимый для переопределений, интерфейсных таблиц наследников и `catch`
по классу, предоставляет аспект `ClassDescriptor` по правилам
[реализации извне](../contracts.md#реализация-извне). Отдельного контракта описателя нет: `ClassDescriptor`
реализует для иерархии `ImplicitlyDestroyable`, `ClassOf`, `Is` и `As`
([встроенные контракты](built-in-contracts.md#openclass)).

---

[Документация](../README.md) · [Контракты](../contracts.md) · [Runtime языка Efen](README.md) · [Память](../memory/README.md)
