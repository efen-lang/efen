# `std::math`: математика

[Документация](../README.md) · [Вещественные числа](../types/constants.md#вещественные-числа) · [Время](time.md) · [Случайные числа](random.md)

```efen
use std::math

let side = sqrt(3.0 * 3.0 + 4.0 * 4.0)   // 5.0
let height = 10.0 * sin(PI / 6.0)        // около 5.0
let grown = 1000.0 * pow(1.05, 10.0)     // вклад под 5 % через 10 лет
let whole = Int(round(2.5))              // 3
let cents = round(3.14159 * 100.0) / 100.0   // 3.14
let far = abs(-7)                        // 7
```

`min` и `max` доступны без `use`, их описывает [раздел о сравнении](../types/constants.md#сравнение).

## Функции

```efen
const PI: Float

fn abs<T: Number & ImplicitlyCopyable>(x: T) -> T    // модуль любого числа, целого или вещественного

fn sqrt(x: Float) -> Float      // квадратный корень
fn pow(x: Float, y: Float) -> Float   // x в степени y
fn exp(x: Float) -> Float       // e в степени x
fn ln(x: Float) -> Float        // натуральный логарифм
fn log2(x: Float) -> Float
fn log10(x: Float) -> Float

fn sin(x: Float) -> Float       // углы — в радианах
fn cos(x: Float) -> Float
fn tan(x: Float) -> Float
fn asin(x: Float) -> Float      // от -PI/2 до PI/2
fn acos(x: Float) -> Float      // от 0 до PI
fn atan(x: Float) -> Float      // от -PI/2 до PI/2
fn atan2(y: Float, x: Float) -> Float   // угол точки (x, y), от -PI до PI

fn floor(x: Float) -> Float     // целое не больше x: floor(-1.5) == -2.0
fn ceil(x: Float) -> Float      // целое не меньше x: ceil(-1.5) == -1.0
fn round(x: Float) -> Float     // ближайшее целое, половина — от нуля: round(2.5) == 3.0, round(-2.5) == -3.0
```

- `floor`, `ceil` и `round` дают `Float`. Целое получает явное преобразование: `Int(floor(x))`; число, которое не
  помещается в `Int`, бросает в нём `OverflowError`. Дробную часть отбрасывает само преобразование: `Int(-1.5) == -1`.
- Натуральный логарифм — `ln`, как в Kotlin и Rust. Имя `log` свободно для журнала программы.
- `Float32` считают через `Float`: `Float32(sqrt(Float(x)))`.

## Края

Вещественная функция не бросает исключений: как и [деление на ноль](../types/constants.md#особые-значения), она даёт
особое значение.

| Вызов | Результат |
|---|---|
| `sqrt(-1.0)`, `ln(-1.0)`, `asin(2.0)`, `pow(-8.0, 0.5)` | NaN |
| `ln(0.0)` | `-inf` |
| `exp(1000.0)`, `pow(0.0, -1.0)` | `inf` |
| `sin(Float.INFINITY)` | NaN |
| `pow(x, 0.0)` для любого `x`, `pow(1.0, y)` для любого `y` | `1.0`, даже если другой аргумент — NaN (IEEE 754) |
| любая другая функция от NaN | NaN |
| `abs(-0.0)`, `abs(-Float.INFINITY)` | `0.0`, `inf` |
| `abs(Int.min)` | `OverflowError`, как у `-Int.min`: такого положительного `Int` нет |

`abs` целого без проверок (`RawInt`) от наименьшего числа даёт его же, как унарный минус этого типа.

## Точность

`sqrt`, `abs`, `floor`, `ceil` и `round` точны: результат — ближайший `Float` к настоящему ответу. Остальные функции
ошибаются меньше чем на одну единицу последнего разряда. Их считает код библиотеки, а не библиотека C системы, поэтому
одни и те же аргументы дают одни и те же биты на каждой платформе.

## Чего нет в первой версии

Степень целого, остаток IEEE 754, `cbrt`, `hypot`, гиперболические функции, `clamp` (пишется `min(max(x, low), high)`),
варианты для `Float32`.
