# `std::process`: другая программа

[Документация](../README.md) · [Пути и временные файлы](files.md) · [Время](time.md)

`runProgram` запускает программу, ждёт её конца и отдаёт всё, что она написала. `ChildProcess.start` запускает и сразу
возвращается: с программой работают, пока она идёт.

```efen
use std::process

let log = runProgram("git", ["log", "-1", "--format=%s"], folder: "project")
if log.status.succeeded() {
    print(log.outputText())
} else {
    print("git: ${log.status}: ${log.errorText()}")    // git: code 128: fatal: not a git repository…
}

let sorted = runProgram("sort", input: "груша\nабрикос\n").outputText()    // "абрикос\nгруша\n"
```

В этом же модуле — `exit`, `arguments` и `environment`: конец своей программы и то, с чем её запустили.

## Запустить и дождаться

```efen
fn runProgram(
    program: String,
    arguments: read Slice<String> = [],      // ["-l"], [+String] или часть списка
    folder: String? = null,                  // где она работает; null — там же, где эта
    environment: [String: String] = [:],     // её переменные вдобавок к переменным этой программы
    inheritEnvironment: Bool = true,         // false — только названные
    input: String = "",                      // её стандартный ввод; можно и `read Slice<Byte>`
    limit: Duration? = null                  // сколько ей можно работать; null — сколько угодно
) -> own ProgramResult throws IOError

class ProgramResult {
    let status: ExitStatus
    let output: [+Byte]                      // всё, что она написала в стандартный вывод
    let errorOutput: [+Byte]                 // и в вывод ошибок
    fn outputText -> String throws NotText   // то же текстом
    fn errorText -> String throws NotText
}

struct ExitStatus {
    let code: Int?                           // null, если её остановил сигнал
    let signal: Int?                         // номер этого сигнала
}
fn succeeded -> Bool                         // метод ExitStatus: код 0
```

- **Оболочки нет.** Аргументы — список, и каждый приходит в программу как есть: пробелы, кавычки, `*` и `$` ничего не
  значат. Одну строку библиотека не режет. Кому нужна оболочка, запускает её сам: `runProgram("sh", ["-c", copy line])`.
- **Имя без `/`** ищется в папках из `PATH` этой программы; относительные папки в нём, например `.`, пропускаются. Имя
  с `/` — путь от рабочей папки этой программы, даже если назван `folder`.
- **Код не 0 — ответ, а не исключение.** `grep` кодом 1 говорит «не нашёл». Исключение бросает только то, что не удалось
  запустить или прочитать.
- Оба вывода читаются одновременно, пока подаётся ввод, поэтому ни одна труба не переполняется и две программы не ждут друг
  друга. Всё прочитанное лежит в памяти.
- Байты и текст разделены, как `readBytes` и `readFile`: вывод не в UTF-8 не портит результат, `NotText` бросает только
  `outputText`. Каждый вызов `outputText` создаёт новую строку.
- **Срок `limit`** идёт от запуска до конца программы и её вывода. Когда он вышел, `runProgram` останавливает программу,
  как `kill`, дожидается её конца и бросает `TimeoutError`; прочитанное к этому времени пропадает. Фоновых программ,
  которые она оставила, он тогда не ждёт.
- Вызов останавливает весь поток, как `sleep`.

## Запустить и работать дальше

```efen
let make = ChildProcess.start("make", ["-j4"], output: .pipe)
defer (take make).kill()                     // сразу после запуска: на каждом выходе, и при исключении
for line in make.output!.lines() {           // строки приходят, пока make работает
    check(line)                              // может бросить: make остановит defer
}
guard let status = make.tryWait(limit: Duration(seconds: 10)) else { throw Stuck() }
print("${status}")                           // code 0
```

```efen
class ChildProcess {
    static fn start(program, arguments, folder, environment, inheritEnvironment,    // как у runProgram
                    input: ChildStream = .inherit, output: ChildStream = .inherit,
                    errorOutput: ChildStream = .inherit) -> own ChildProcess throws IOError

    let id: Int                                      // её номер в системе
    var input: own ChildInput?                       // есть, если input: .pipe
    var output: own File?                            // есть, если output: .pipe; читается, как файл
    var errorOutput: own File?

    mut fn closeInput                                // конец ввода; input становится null
    mut fn tryWait -> ExitStatus?                    // null, пока она работает; можно звать снова
    mut fn tryWait(limit: Duration) -> ExitStatus?   // ждёт не дольше limit
    mut fn terminate throws IOError                  // просит закончить: SIGTERM

    // один из трёх обязателен на каждом выходе; каждый забирает значение
    own fn wait -> ExitStatus                        // закрывает ввод и ждёт, сколько понадобится
    own fn kill throws IOError                       // останавливает сразу, SIGKILL, и дожидается конца
    own fn leaveRunning                              // закрывает свои концы труб; она работает дальше
}

enum ChildStream {
    inherit                                  // тот же, что у этой программы: терминал, файл
    pipe                                     // труба между двумя программами
    none                                     // ничего: ввод сразу кончается, вывод пропадает
}

class ChildInput {
    conforms ByteSink
    mut fn write(text: String) throws IOError
    mut fn write(bytes: read Slice<Byte>) throws IOError
}
```

Сервер просят закончить и дают ему на это время:

```efen
let server = ChildProcess.start("./server", ["--port", "8080"])
defer (take server).kill()
checkServer()
server.terminate()
if let status = server.tryWait(limit: Duration(seconds: 5)) { print("${status}") }    // не успел — остановит defer
```

Одной строкой, с выводом в терминал: `ChildProcess.start("make").wait()`.

- После конца программы `tryWait` даёт тот же ответ, `terminate` не делает ничего, а `kill` только освобождает её.
  Чужую программу с тем же номером они не заденут.
- `tryWait(limit:)` ввод не закрывает. Программе, которая ждёт конца ввода, сначала нужен `closeInput`.
- `ChildInput` не держит буфера: написанное сразу уходит программе, `flush` не нужен.
- Система отказывает в сигнале программе с чужими правами, например запущенной через `sudo`. Тогда `terminate` и `kill`
  бросают `AccessDenied`, и `kill` конца не ждёт: программа работает дальше. Из `defer` это исключение выходит, как любое
  другое ([`defer`](../blocks/guard.md#defer--отложенное-выполнение)): если функция уже покидает своё исключение, оно
  остаётся главным, а отказ попадает в его `suppressed`.
- `kill` программы, которая застряла внутри вызова системы, стоит, пока та не выйдет из него.
- **Труба вмещает немного**, в Linux обычно 64 КБ. Кто пишет в полную, стоит, пока из неё не прочтут. Отсюда три правила:
  - `wait` и `tryWait` труб вывода не читают: сначала читают до конца, потом ждут.
  - Если открыты обе трубы вывода, а читается одна, программа встанет на второй.
  - `input!.write(big)` программе, которая сразу отвечает, как `cat` с `output: .pipe`, останавливает обе: она ждёт,
    пока прочтут её ответ, а эта — пока примут ввод.

  `runProgram` пишет и читает всё сразу, и с ним этого не бывает.

## Чем кончается запущенная программа

Это говорит код: `wait`, `kill` или `leaveRunning`. Сама библиотека ничего не останавливает, не ждёт и не отпускает.
Забытая программа — ошибка, как открытый `FileWriter` ([явный деструктор](../disposable.md#явный-деструктор)).

Привычка — `defer (take p).kill()` сразу после запуска. Под таким `defer` код завершения берут из `tryWait(limit:)`:
`(take p).wait()` забрал бы значение второй раз.

Программу, которая должна пережить эту, отпускают:

```efen
ChildProcess.start("gimp", ["a.png"], output: .none, errorOutput: .none).leaveRunning()
```

| Как значение кончается | Что с программой |
|---|---|
| конец блока, `return`, конец `main`, исключение | то, что сказал код; ничего не сказал — ошибка с именем значения |
| кончился объект, в поле которого она лежит | то, что сделал деструктор его класса; не сделал — та же ошибка |
| кончился список программ | его расходует `drain(each:)`; иначе та же ошибка |
| `exit`, сбой, сигнал этой программе | ничего не выполняется: она работает дальше, её трубы закрыты. Перед `exit` её останавливают сами |

Список: закончивших убирают по одной, остальных останавливают.

```efen
var at = 0
while at < running.count {
    if let status = running[at].tryWait() {
        print("${status}")
        running.remove(at: at)!.kill()       // она уже кончилась: kill только освобождает её
    } else {
        at += 1
    }
}

(take running).drain(each: (child) => {
    try { (take child).kill() } catch e: IOError { print("${e}") }
})
```

Поле: деструктор не бросает, поэтому `kill` стоит в `try`.

```efen
class Player {
    conforms Destructible

    var sound: own ChildProcess

    @destructor fn stop {
        try { (take self.sound).kill() } catch e: IOError { print("${e}") }
    }
}
```

- `kill` останавливает одну программу, а не те, что запустила она.
- Своей вспомогательной программе дают `input: .pipe`, и она заканчивает работу, когда её ввод кончился. Тогда она
  кончится вместе с этой, как бы та ни умерла: трубу закроет система.
- После `leaveRunning` и после отказа в `kill` кончившаяся программа остаётся в списке процессов, пока жива эта.
- Забытое значение ищет FLOW. Сегодня это замечание, которое сборку не останавливает, а о выходе через исключение FLOW
  пока молчит.

## Края

| Случай | Результат |
|---|---|
| программы нет | `FileNotFound: start gti` |
| нет права её запустить, или это папка | `AccessDenied: start notes.txt` |
| нет папки `folder` | `FileNotFound: enter project`: в ошибке папка, а не программа |
| файл не программа и без строки `#!` | `OtherIOError` с номером системы |
| нулевой байт в аргументе или переменной, `=` в имени переменной | `BadArgument: start git`, программа не запускалась |
| программу остановил сигнал | `code` — `null`, `signal` — его номер, `succeeded()` — `false`; текст — `signal 9` |
| программа закрыла ввод раньше времени | `runProgram` бросает остаток ввода и отдаёт результат; `ChildInput.write` бросает `BrokenPipe`, эта программа не останавливается |
| программа оставила свою фоновую с тем же выводом | `runProgram` ждёт, пока вывод закроет и она |
| вышел `limit` | `TimeoutError: run make: no end in 5s`; программа остановлена |
| `kill` программы с чужими правами | `AccessDenied: kill sudo`; она работает дальше. `runProgram`, у которого вышел срок, бросает `TimeoutError`, а отказ лежит в его `suppressed` |

`BadArgument`, `BrokenPipe` и `TimeoutError` — новые виды `IOError`, рядом с `BadPath`. Все ошибки запуска приходят из
самого вызова `runProgram` или `start`, а не из `wait`.

## Windows

- Там программа получает одну строку, а не список. Библиотека собирает её по правилам, по которым программы на C делят её
  обратно. `cmd.exe` делит иначе, поэтому файлы `.bat` и `.cmd` не запускаются: `BadArgument`.
- Имя без `\` ищется только в `PATH`, а не в рабочей папке; `.exe` можно не писать.
- Сигналов нет: `signal` всегда `null`, а `terminate` останавливает сразу, как `kill`.

## Чего нет в первой версии

Вывод сразу в файл; оба вывода в одной трубе; цепочка `a | b`; другие сигналы; группа процессов и остановка всего
дерева; терминал (`pty`); пользователь и права новой программы.
