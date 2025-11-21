# Python Functions

Решение двух задач с функциями на Python.

## Задание 1: Сумма чисел в диапазоне

Функция `sum_distance(from_num, to_num)` суммирует все числа от `from_num` до `to_num` включительно. Если первое число больше второго, они автоматически меняются местами.

**Примеры:**
```python
sum_distance(1, 5)   # 15 (1+2+3+4+5)
sum_distance(5, 1)   # 15 (автоматически меняет на 1, 5)
sum_distance(10, 15) # 75
```

## Задание 2: Обрезка и повторение строки

Функция `trim_and_repeat(string, offset=0, repetitions=1)` обрезает строку слева на `offset` символов и повторяет её `repetitions` раз.

**Параметры по умолчанию:**
- `offset = 0` (не обрезать)
- `repetitions = 1` (не повторять)

**Примеры:**
```python
trim_and_repeat('hello')           # 'hello'
trim_and_repeat('hello', 2)        # 'llo'
trim_and_repeat('hello', 0, 3)     # 'hellohellohello'
trim_and_repeat('hello', 2, 3)     # 'llollollo'
```

## Запуск

Запустите код в Python, Jupyter Notebook или Google Colab.
