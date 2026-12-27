# `std::random`: случайные числа

[Документация](../README.md) · [Математика](math.md) · [Время](time.md)

```efen
use std::random

var random = Random.fromSystem()                 // начало — случайные байты системы
let dice = random.int(1..6)                      // 1, 2, 3, 4, 5 или 6
let chance = random.float()                      // от 0.0 до 1.0, без 1.0

let names = ["Аня", "Боря", "Вера"]
print(names[random.int(0..<names.count)])        // одно из имён

var cards = [1, 2, 3, 4, 5]
random.shuffle(cards)                            // перемешаны на месте

var same = Random(seed: 42)                      // каждый запуск даёт одни и те же числа
let token = systemRandomBytes(32)                // для ключа или пароля
```

## Где живёт состояние

Генератор — обычное значение, 32 байта. Он лежит в переменной программы, и его держит тот, кто его создал. Общего
генератора, который библиотека хранит сама, нет, поэтому нет и функции `random()` без генератора. Каждое число меняет
состояние, и это видно в правах: переменная — `var`, параметр — `mut`:

```efen
fn roll(random: mut Random) -> Int { return random.int(1..6) + random.int(1..6) }

var random = Random(seed: 42)
let sum = roll(random)
```

Копию делает только явный `copy random`; она повторит те же числа, что и оригинал.

## Функции

```efen
struct Random { … }

Random(seed: 42)                                 // начало — число программы
static fn fromSystem -> Random                   // начало — байты системы

// 1..6 или 0..<6, все числа равновероятны
mut fn int<Upper: IntervalBound>(range: Interval<Int, .inclusive, Upper>) -> Int
mut fn float -> Float                            // 0.0 <= x < 1.0
mut fn bool -> Bool
mut fn shuffle<T: Movable>(items: mut [T])       // переставляет элементы, ничего не копирует
mut fn shuffle<T: Movable>(items: mut [+T])

fn systemRandomBytes(count: Int) -> [+Byte]      // байты системы, без генератора
```

- Одно начало даёт одни и те же числа на каждой платформе и в каждой версии библиотеки. Алгоритм назван: `xoshiro256**`,
  его состояние из `seed` получает SplitMix64.
- `Random` не годится для паролей, ключей и токенов: по нескольким числам вычисляют следующие. Для них —
  `systemRandomBytes`.

## Края

| Вызов | Результат |
|---|---|
| `random.int(5..<5)`, `random.int(6..1)` | `EmptyRange`: числа, которое можно вернуть, нет. Границы местами не меняются |
| `random.int(3..3)` | `3` |
| `random.int(Int.min..Int.max)` | любое `Int` |
| `shuffle` пустого массива или одного элемента | массив как был |
| `systemRandomBytes(0)` | пустой массив |
| система не даёт случайных байтов | `fromSystem` и `systemRandomBytes` бросают `NoSystemRandom`. Более слабой замены библиотека не ставит |

`EmptyRange` — сбой ([`Fault`](../throws.md#иерархия)), как `BoundsError` у `items[i]`: границы часто приходят из данных,
`0..<items.count`.

## Чего нет в первой версии

Другие распределения (нормальное и прочие), выбор с весами, вещественное число из диапазона
(`low + random.float() * (high - low)`), выбор элемента одной функцией: строка с `names[…]` выше показывает, что
элемент читается на месте, без копии.
