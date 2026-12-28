# `std::base64`: байты текстом

[Документация](../README.md) · [JSON](json.md) · [Строки](../types/strings.md)

Base64 записывает любые байты 64 буквами ASCII: так их кладут в JSON, адрес страницы или заголовок. По RFC 4648.

```efen
use std::base64

let text = encodeBase64(readBytes("logo.png"))   // iVBORw0KGgo…
let bytes = decodeBase64(text)

let token = encodeBase64(systemRandomBytes(32), alphabet: .url, padding: false)   // для адреса страницы
let claims = String.fromBytes(decodeBase64(part, alphabet: .url, padding: false)) // часть JWT
```

## Функции

```efen
enum Base64Alphabet {
    standard                                     // … + /
    url                                          // … - _, можно ставить в адрес и в имя файла
}

fn encodeBase64(bytes: read Slice<Byte>, alphabet: Base64Alphabet = .standard, padding: Bool = true) -> String
fn decodeBase64(text: read StringSlice, alphabet: Base64Alphabet = .standard, padding: Bool = true) -> [+Byte]
    throws Base64Error

class Base64Error: Exception {
    let at: Int                                  // номер символа, с 0
    let expected: String
}
```

`padding` говорит, дополнен ли текст знаками `=` до длины, кратной четырём. Чтение требует ровно того, что названо:
алфавит и дополнение не угадываются.

## Края

| Текст | Результат |
|---|---|
| `""` | пустой массив; пустые байты дают `""` |
| буква не из алфавита: `Zm9v!A==`, `-` в обычном алфавите, пробел, перевод строки | `Base64Error` на этой букве |
| `Zg` при `padding: true` | `Base64Error` в конце текста: нужен `=` |
| `Zg==` при `padding: false` | `Base64Error` на первом `=` |
| `Z`: одна буква в последней четвёрке — это 6 бит, на байт не хватает | `Base64Error` в конце текста |
| `Zh==`: в последней букве биты, которые не вошли в байт, не нулевые | `Base64Error` на `h`: у одних байтов одна запись |
| `=` в середине: `Zg==Zg==` | `Base64Error` на букве после `==` |

Base64 — не шифр: прочитать его может любой.

## Чего нет в первой версии

Чтение и запись по частям, пропуск переводов строк (MIME), base32 и base16.
