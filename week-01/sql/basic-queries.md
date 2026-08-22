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

### 2. Посчитать сумму заказов пользователя с ID = 10
```sql
SELECT SUM(amount) AS total_spent 
FROM orders 
WHERE user_id = 10 AND status = 'completed';
Результат выполнения (sqliteonline):total_spent200
SELECT orders.id, users.email, orders.amount
FROM orders
JOIN users ON orders.user_id = users.id;
Результат выполнения (sqliteonline):idemailamount1user10@example.com1502user10@example.com503user11@example.com200