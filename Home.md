# Функциональные требования
1. Добавление категории
2. Редактирование категории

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

| Поле        | Тип             |
|-------------|-----------------|
| id          | BigInteger      |
| name        | String          |
| categoryId  | long            |
| description | String          |
| price       | BigDecimal      |

### CharacteristicValue

| Поле              | Тип    |
|-------------------|--------|
| characteristicId  | long   |
| productId         | long   |
| value             | String |



