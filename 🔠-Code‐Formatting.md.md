# 🎨 Форматиране на кода

- 4 интервала за отстъп (indentation)
- Отварящите скоби на нов ред:
```csharp
public void Execute()
{
    // Логика
}

---

## 🧱 `SOLID-Principles.md`

```markdown
# 🧠 SOLID Принципи

## S – Single Responsibility
Всеки клас трябва да има само една отговорност.

## O – Open/Closed
Кодът трябва да е отворен за разширение, но затворен за модификация.

## L – Liskov Substitution
Обектите от наследени класове трябва да могат да заместят обекти от базовите.

## I – Interface Segregation
По-добре много малки интерфейси, отколкото един голям.

## D – Dependency Inversion
Зависимостите да са към абстракции, не към конкретни класове.

```csharp
public interface IMessageSender
{
    void Send(string message);
}

---

## ✅ `Clean-Code.md`

```markdown
# 🧼 Принципи на чистия код

- Един метод = една отговорност
- Класовете да са малки и фокусирани
- Избягвай дублиране на код (DRY)
- Имената трябва да са описателни: `ValidateOrder`, не `ValOrd`
- Коментарите да обясняват „защо“, не „как“

