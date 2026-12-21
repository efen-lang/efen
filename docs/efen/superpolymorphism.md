# Суперполиморфизм

В большинстве случаев класс реализует интерфейс статически —
во время создания объекта все методы интерфейса уже известны.

Однако иногда возникает необходимость в динамическом определении методов интерфейса на этапе выполнения программы.
Это называется **суперполиморфизмом**.

> **Суперполиморфизм** — возможность класса делегировать реализацию интерфейса динамически изменяемому свойству.

## Синтаксис

Класс объявляет интерфейс как свойство с помощью ключевого слова `interface`:

```efen
interface Drawable {
    fn draw
    mut fn resize(scale: Float)
}

class Shape {
    implements Drawable

    // Динамическая реализация интерфейса
    interface drawable: Drawable

    var x: Float
    var y: Float
}
```

Когда у класса есть свойство `interface drawable: Drawable`, это означает:
1. Класс реализует интерфейс `Drawable`
2. Все вызовы методов `Drawable` автоматически делегируются свойству `drawable`
3. Свойство `drawable` можно изменять в runtime

## Использование

```efen
strategy SVGDrawing for Drawable {
    fn draw {
        print("Drawing as SVG")
    }

    fn resize(scale: Float) {
        print("Resizing SVG by ${scale}")
    }
}

strategy CanvasDrawing for Drawable {
    fn draw {
        print("Drawing on Canvas")
    }

    fn resize(scale: Float) {
        print("Resizing Canvas by ${scale}")
    }
}

let shape = Shape(x: 10.0, y: 20.0)

// Устанавливаем реализацию через SVG
shape.drawable = SVGDrawing
shape.draw()  // Выведет: "Drawing as SVG"

// Меняем реализацию на Canvas
shape.drawable = CanvasDrawing
shape.draw()  // Выведет: "Drawing on Canvas"
```

## Материализация стратегии

Свойство `interface drawable: Drawable` хранит только **материализованную стратегию**. Экземпляр класса, который
реализует `Drawable`, в него положить нельзя.

**Материализация стратегии** — компилятор превращает стратегию в настоящую структуру данных интерфейсного типа:
таблицу указателей на методы стратегии, разложенную по интерфейсу. Её строит компилятор, а не программист, как
правило один раз на программу (один раз на каждую инстанциацию обобщённой стратегии).

- Присваивание `shape.drawable = SVGDrawing` записывает в свойство указатель на эту структуру.
- Вызов `shape.draw()` идёт через неё, и `self` в методе стратегии — владелец свойства, `shape`.
- Проекция `interface I from S` объявляет новый интерфейс из стратегии ([интерфейсы](interfaces.md#явное-создание-интерфейса));
  проекцию тоже можно материализовать.

Слово «материализация» у обобщений сохраняет свой смысл: одно слово, два контекста. Решение Edmond 2026-12-19
(amber DECISIONS 2026-12-19-01, пункт 8).

## Пример: Система рендеринга

```efen
interface Renderer {
    fn render(scene: Scene)
    fn clear
}

strategy OpenGLRenderer for Renderer {
    fn render(scene: Scene) {
        // Рендеринг через OpenGL
    }

    fn clear {
        // Очистка OpenGL буфера
    }
}

strategy VulkanRenderer for Renderer {
    fn render(scene: Scene) {
        // Рендеринг через Vulkan
    }

    fn clear {
        // Очистка Vulkan буфера
    }
}

class GraphicsEngine {
    implements Renderer

    interface renderer: Renderer

    var scenes: [Scene]

    fn renderAll {
        for scene in self.scenes {
            self.render(scene: scene)  // Делегируется renderer.render()
        }
    }
}

let engine = GraphicsEngine()

// Пользователь выбирает API
if userPreference == "opengl" {
    engine.renderer = OpenGLRenderer
} else {
    engine.renderer = VulkanRenderer
}

engine.renderAll()  // Использует выбранный рендерер
```

## Множественные интерфейсы

Класс может иметь несколько динамических интерфейсов:

```efen
interface Drawable {
    fn draw
}

interface Serializable {
    fn serialize -> String
    fn deserialize(data: String)
}

class Document {
    implements Drawable, Serializable

    interface drawable: Drawable
    interface serializer: Serializable

    var content: String
}

let doc = Document(content: "Hello")

// Устанавливаем разные стратегии
doc.drawable = PDFDrawing
doc.serializer = JSONSerializer

doc.draw()  // Использует PDFDrawing
let data = doc.serialize()  // Использует JSONSerializer
```

## Комбинация со статическими методами

Класс может комбинировать статические и динамические реализации:

```efen
interface Drawable {
    fn draw
    fn clear
}

class Shape {
    implements Drawable

    interface drawable: Drawable  // Динамическая реализация draw()

    // Статическая реализация clear()
    fn clear {
        print("Clearing shape")
    }
}

let shape = Shape()
shape.drawable = SVGDrawing

shape.draw()   // Делегируется drawable.draw()
shape.clear()  // Вызывает статический метод Shape.clear()
```

## Отличие от агрегации

**Агрегация (обычное свойство):**
```efen
class Shape {
    var renderer: Renderer  // Просто свойство
}

let shape = Shape()
shape.renderer.draw()  // Явный вызов через свойство
```

**Суперполиморфизм:**
```efen
class Shape {
    implements Drawable

    interface drawable: Drawable  // Динамический интерфейс
}

let shape = Shape()
shape.draw()  // Автоматическая делегация к drawable.draw()
```

Разница:
- **Агрегация**: нужно явно обращаться к свойству `shape.renderer.draw()`
- **Суперполиморфизм**: вызов напрямую `shape.draw()`, делегация автоматическая

## Когда использовать суперполиморфизм

**Используйте суперполиморфизм, когда:**
- Реализация интерфейса должна выбираться или меняться во время выполнения
- Нужна стратегия, но объект сам должен выглядеть как реализация интерфейса
- Требуется прозрачная замена поведения без изменения API
- Plugin-архитектура с динамической загрузкой реализаций

**Используйте обычную реализацию интерфейса, когда:**
- Реализация известна на этапе компиляции
- Поведение не меняется во время жизни объекта
- Важна производительность (статическая диспетчеризация)

**Используйте агрегацию, когда:**
- Нужен явный доступ к вложенному объекту
- Отношение "имеет" важнее отношения "является"
- Не нужна автоматическая делегация

## Производительность

Суперполиморфизм добавляет один уровень косвенности:

```
shape.draw() → shape.drawable → таблица материализованной стратегии → draw(self: shape)
```

Это медленнее статической реализации, но дает максимальную гибкость во время выполнения.
