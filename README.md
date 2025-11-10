Домашнє завдання 6 - Основи роботи з класами

# Опис проєкту

Базова реалізація системи керування адресною книгою з використанням ООП.

# Структура класів

## Field
Базовий клас для полів запису.

## Name (наслідує Field)
Клас для зберігання імені контакту. Обов'язкове поле.

## Phone (наслідує Field)
Клас для зберігання номера телефону з валідацією (10 цифр).

## Record
Клас для зберігання інформації про контакт:
- `name` - об'єкт Name
- `phones` - список об'єктів Phone

**Методи:**
- `add_phone(phone)` - додає телефон
- `remove_phone(phone)` - видаляє телефон
- `edit_phone(old_phone, new_phone)` - редагує телефон
- `find_phone(phone)` - шукає телефон

## AddressBook (наслідує UserDict)
Клас для зберігання та управління записами.

**Методи:**
- `add_record(record)` - додає запис
- `find(name)` - шукає запис за ім'ям
- `delete(name)` - видаляє запис за ім'ям

# Валідація

- **Телефон**: має складатися рівно з 10 цифр

# Приклад використання

```python
from collections import UserDict

# Створення нової адресної книги
book = AddressBook()

# Створення запису для John
john_record = Record("John")
john_record.add_phone("1234567890")
john_record.add_phone("5555555555")

# Додавання запису John до адресної книги
book.add_record(john_record)

# Створення та додавання нового запису для Jane
jane_record = Record("Jane")
jane_record.add_phone("9876543210")
book.add_record(jane_record)

# Виведення всіх записів у книзі
for name, record in book.data.items():
    print(record)

# Знаходження та редагування телефону для John
john = book.find("John")
john.edit_phone("1234567890", "1112223333")

print(john)  # Contact name: John, phones: 1112223333; 5555555555

# Пошук конкретного телефону в записі John
found_phone = john.find_phone("5555555555")
print(f"{john.name}: {found_phone}")  # 5555555555

# Видалення запису Jane
book.delete("Jane")
```

## Очікуваний вивід

```
Всі записи в адресній книзі:
Contact name: John, phones: 1234567890; 5555555555
Contact name: Jane, phones: 9876543210

Після редагування John:
Contact name: John, phones: 1112223333; 5555555555

Знайдений телефон для John: 5555555555

Після видалення Jane:
Contact name: John, phones: 1112223333; 5555555555
```