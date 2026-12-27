# `std::time`: время

[Документация](../README.md) · [Математика](math.md) · [Случайные числа](random.md)

У программы два разных вопроса о времени, и у каждого свой тип. «Сколько это длилось?» — `Stopwatch`: его часы идут
только вперёд. «Который сейчас час?» — `Time`: эти часы переводит человек или сеть, и они могут пойти назад.

```efen
use std::time

let watch = Stopwatch.start()
buildReport()
print("отчёт готов за ${watch.elapsed()}")       // отчёт готов за 12.3ms

if watch.elapsed() > Duration(seconds: 2) { print("слишком долго") }

let now = Time.now()
print("сейчас ${now}")                           // сейчас 2026-12-27T10:15:00.250Z
let expires = now.plus(Duration(minutes: 30))
sleep(Duration(milliseconds: 100))
print(expires.since(Time.now()).inSeconds())     // около 1799.9
```

## `Duration`: длительность

```efen
struct Duration {
    let nanoseconds: Int                    // Duration(nanoseconds: 500)
}

Duration(microseconds: 20)                  // и milliseconds, seconds, minutes, hours: целое число единиц
Duration(milliseconds: 1500)

fn inSeconds -> Float                       // 1.5
fn inWholeMilliseconds -> Int               // 1500, остаток отброшен
fn plus(other: Duration) -> Duration
fn minus(other: Duration) -> Duration       // может быть отрицательной
fn times(count: Int) -> Duration
```

- Единица стоит в имени аргумента, поэтому `sleep(5)` не соберётся: непонятно, пять чего.
- Длительности сравнивают знаками `<`, `==` и остальными. Сложение — метод `plus`, а не `+`: контракт
  [`Arithmetic`](../runtime/lang-roles.md#контракты-операторов) вместе с `+` требует умножить длительность на
  длительность, а это не длительность.
- Самая большая длительность — около 292 лет. Больше — `OverflowError`.
- Текст берёт самую крупную единицу из `s`, `ms`, `us`, `ns`, которых в длительности не меньше одной: `1.5s`, `12.3ms`,
  `850ns`, `0s`. Число точное, без округления: `1.000000001s`. Минут в нём нет: `90s`.

## `Stopwatch`: сколько прошло

```efen
struct Stopwatch { … }

static fn start -> Stopwatch
fn elapsed -> Duration                      // с момента start; никогда не меньше прошлого ответа
```

`elapsed` ничего не останавливает и не сбрасывает: его зовут сколько угодно раз. Новый отсчёт — новый `Stopwatch`.
Входит ли в него сон компьютера, решает система: в Linux не входит.

## `Time`: который час

```efen
struct Time { … }

static fn now -> Time
Time(unixSeconds: 1_700_000_000)            // секунды с 1970-01-01 00:00 UTC
Time(unixMilliseconds: 1_700_000_000_000)
fn unixSeconds -> Int                       // для файла, базы, сети
fn unixMilliseconds -> Int
fn plus(duration: Duration) -> Time
fn since(earlier: Time) -> Duration
```

- `later.since(earlier)` бывает отрицательным: если часы перевели назад между двумя `Time.now()`, второй момент раньше
  первого. Это не ошибка, `Time` так и показывает. Длительность работы измеряют `Stopwatch`.
- Моменты сравнивают знаками `<`, `==` и остальными.
- Текст — UTC по ISO 8601 с миллисекундами: `2026-12-27T10:15:00.250Z`.
- `Time` хранит наносекунды и охватывает годы от 1678 до 2261. За ними — `OverflowError`.

## `sleep`: подождать

```efen
fn sleep(duration: Duration)
```

Останавливает весь поток не меньше чем на `duration`; другие корутины этого потока тоже стоят (эффект
[`Blocking`](../shared.md#эффекты-ожидания)). Ноль и отрицательная длительность возвращаются сразу.

## Время в тесте

Время даёт контракт `Clock`, и тестовая сборка меняет его реализацию, как `Disk` у `std::files`:

```efen
provide { std { Clock: ManualClock } }

// в тесте
ManualClock.set(Time(unixSeconds: 0))
let watch = Stopwatch.start()
sleep(Duration(hours: 1))                   // не ждёт, а переводит часы на час
watch.elapsed() == Duration(hours: 1)       // true
```

`ManualClock.advance(duration)` переводит часы без `sleep`. Эти часы у каждого потока свои.

## Чего нет в первой версии

Дни, месяцы, часовые пояса, разбор даты из текста, таймер, который сам вызывает функцию. Дня нет и у `Duration`: при
переводе часов в сутках бывает 23 или 25 часов.
