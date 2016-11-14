# Функциональные требования
1. Просмотр информации о категориях товаров
2. Добавление категории товаров
3. Редактирование категории товаров
4. Удаление категории товаров
5. Просмотр информации о характеристиках товаров
6. Добавление характеристик товаров
7. Редактирование характеристик товаров
8. Удаление категории товаров
9. Просмотр информации о товарах
10. Добавление товаров
11. Редактирование товаров
12. Удаление товаров
13. Сохранение данных в файл
14. Загрузка данных из файла
15. Система должна предоставлять пользователю консольный интерфейс работы с программой

# Технические требования
1. Версия java - [1.7](http://www.oracle.com/technetwork/java/javase/downloads/jdk7-downloads-1880260.html)
2. Хранение данных должно быть реализовано in-memory (с помощью статических полей)
3. Сохранение и загрузка данных должны поддерживать форматы xml и json

# Модель

## Диаграмма

![Data Structure](https://raw.githubusercontent.com/ncedu-tlt/console-catalog/master/docs/images/data_structure.png)

## Классы

### Category

| Поле | Тип    |
|------|--------|
| id   | long   |
| name | String |

### CharacteristicGroup

| Поле | Тип    |
|------|--------|
| id   | long   |
| name | String |

### Characteristic

| Поле       | Тип    |
|------------|--------|
| id         | long   |
| name       | String |
| categoryId | long   |
| groupId    | long   |

### Product

| Поле        | Тип        |
|-------------|------------|
| id          | long       |
| name        | String     |
| categoryId  | long       |
| description | String     |

### CharacteristicValue

| Поле              | Тип    |
|-------------------|--------|
| characteristicId  | long   |
| productId         | long   |
| value             | String |

### Market

| Поле | Тип    |
|------|--------|
| id   | long   |
| name | String |

### Price

| Поле      | Тип        |
|-----------|------------|
| marketId  | long       |
| productId | long       |
| amount    | BigDecimal |

