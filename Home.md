# Функциональные требования
1. Добавление категории
2. Редактирование категории

# Технические требования

# Модель

### Category

| Поле | Тип        |
|------|------------|
| id   | BigInteger |
| name | String     |

### Char

| Поле     | Тип        |
|----------|------------|
| id       | BigInteger |
| name     | String     |
| category | Category   |

### CharValue

| Поле  | Тип    |
|-------|--------|
| char  | Char   |
| value | String |

### Product

| Поле        | Тип             |
|-------------|-----------------|
| id          | BigInteger      |
| name        | String          |
| category    | Category        |
| chars       | List<CharValue> |
| description | String          |
| price       | BigDecimal      |



