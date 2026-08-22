# Практика #4: Анализ REST API запросов

## Тестирование публичного API (reqres.in)

### Запрос 1: Получение списка пользователей (GET)
* **URL:** `https://reqres.in/api/users?page=2`
* **Method:** `GET`
* **Expected Status Code:** `200 OK`
* **Response Body (Snippet):**
```json
{
  "page": 2,
  "per_page": 6,
  "total": 12,
  "data": [
    {
      "id": 7,
      "email": "michael.lawson@reqres.in",
      "first_name": "Michael",
      "last_name": "Lawson"
    }
  ]
}