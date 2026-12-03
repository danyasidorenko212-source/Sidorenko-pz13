# Приклади запитів

```bash
curl http://localhost:8080/api/books
curl http://localhost:8080/api/books?genre=Фантастика
curl http://localhost:8080/api/books/1
curl -i -X POST http://localhost:8080/api/books -H "Content-Type: application/json" -d '{"title":"Дюна","price":499,"imageUrl":"/images/dune.jpg","images":[],"description":"Наукова фантастика","genre":"Фантастика","characteristics":[]}'
curl -i -X PUT http://localhost:8080/api/books/1 -H "Content-Type: application/json" -d '{"title":"Дюна","price":520,"imageUrl":"/images/dune.jpg","images":[],"description":"Оновлене видання","genre":"Фантастика","characteristics":[]}'
curl -i -X DELETE http://localhost:8080/api/books/1
curl -i http://localhost:8080/api/books/999
```
