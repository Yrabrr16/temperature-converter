# Конвертер температур

## Опис
Набір функцій на **Python** для переведення температур між шкалами Цельсія (`°C`), Фаренгейта (`°F`) та Кельвіна (`K`), а також консольний скрипт із меню.

## Параметри
* `celsius` (`float | int`) — температура в градусах Цельсія (для `celsius_to_fahrenheit`, `celsius_to_kelvin`).
* `fahrenheit` (`float | int`) — температура в градусах Фаренгейта (для `fahrenheit_to_celsius`, `farenheit_to_kelvin`).
* `kelvin` (`float | int`) — температура в Кельвінах (для `kelvin_to_celsius`).

## Що повертає
* `float` — обчислене значення температури у цільовій шкалі.

## Приклад використання
```python
temp_f = celsius_to_fahrenheit(20)
temp_k = farenheit_to_kelvin(68)
print(temp_f, temp_k)
