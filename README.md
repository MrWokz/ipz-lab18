# Лабораторна робота №18. Патерн Composite

**Мета:** працювати з деревом об'єктів як з єдиним цілим.

Сцена: `Assets/Lab18_Composite/Scenes/Lab18_Composite.unity`. У вікні Hierarchy видно вкладену структуру `World → Village → Group → …`.

## Що реалізовано
- `GameComponents.cs` — `IGameComponent`, листки `Enemy`, `Tree`, `Building`, контейнер `Group` (`Add`, `Remove`, рекурсивний `Render`).
- `Lab18Demo` у Console виводить:

```text
Render World:
  Render Village:
    Render Building
    Render Group:
      Render Enemy
      Render Tree
  Render Enemy
```

- **Самостійна робота:** `UiTree.cs` — UI як дерево (`UiPanel`, `UiButton`, `UiLabel`) із методами `Show()` та `Hide()`; приховування окремої гілки (`Settings`) кнопками.

## Переваги та недоліки
(+) єдиний інтерфейс для листків і груп, рекурсивна обробка; (−) загальний інтерфейс може містити зайві операції для листків.

## Як відкрити
Відкрити теку проєкту в Unity Hub (**Unity 6.3 LTS, 6000.3.29f1**), відкрити сцену з теки `Assets/Lab18_Composite/Scenes` і натиснути **Play**.
