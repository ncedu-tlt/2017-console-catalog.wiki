# Функциональные требования
1. Добавление, редактирование, удаление и просмотр информации о категориях товаров
2. Добавление, редактирование, удаление и просмотр информации о характеристиках товаров
3. Добавление, редактирование, удаление и просмотр информации о товарах

# Технические требования

# Модель

### Category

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

### Product

| Поле        | Тип        |
|-------------|------------|
| id          | long       |
| name        | String     |
| categoryId  | long       |
| description | String     |
| price       | BigDecimal |

### CharacteristicValue

| Поле              | Тип    |
|-------------------|--------|
| characteristicId  | long   |
| productId         | long   |
| value             | String |



