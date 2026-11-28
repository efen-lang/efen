# Метапрограммирование и Compile-time API

[Документация](../README.md) · [Метапрограммирование](../aspects/README.md) · [Amber HIR](https://github.com/efen-lang/amber/blob/main/design/README.md)

Compile-time API — часть метапрограммирования Efen: он позволяет читать и
преобразовывать разрешённый HIR. Модель самого HIR и его стадий ведётся в Amber.

## Метапрограммирование

| Тема | Документ |
|---|---|
| API компилятора и generated HIR | [Compile-time API](index.md) |
| Вычисления времени компиляции | [Метафункции](metafunctions.md) |
| Преобразование деклараций | [Аспекты](../aspects/README.md) |
| Декларативные данные | [Metadata и декораторы](../aspects/metadata.md) |
| Плагины, уровни метакода, песочница, ядро проверки | [Плагины и метакод](plugins.md) |
| Анализ, диагностики, доказательства, вставка кода в режиме | [Плагины компилятора](compiler-plugins.md) |

## Toolchain и интеграция

| Тема | Документ |
|---|---|
| Режимы сборки и диагностики | [Режимы компиляции](../compilation-modes.md), [группы диагностик](../diagnostic-groups.md) |
| Другие frontend-языки | [Диалекты](../dialects.md) |
| Runtime языка Efen | [Готовые контракты, функции и типы](../runtime/README.md) |

Свойства HIR, scheduler и backend-граничницы не дублируются здесь: для них
используйте [Amber design](https://github.com/efen-lang/amber/blob/main/design/README.md).

---

[Документация](../README.md) · [Контракты](../contracts.md) · [Runtime языка Efen](../runtime/README.md) · [Память](../memory/README.md)
