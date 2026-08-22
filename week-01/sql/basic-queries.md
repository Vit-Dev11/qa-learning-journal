# Практика #5: Запросы к базе данных (SQL)

## Схема БД
* Таблица `users` (`id`, `email`, `status`, `created_at`)
* Таблица `orders` (`id`, `user_id`, `amount`, `status`)

---

## Запросы

### 1. Выбрать всех активных пользователей
```sql
SELECT id, email 
FROM users 
WHERE status = 'active';