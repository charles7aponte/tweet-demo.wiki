

![Diagrama sin título drawio](https://github.com/user-attachments/assets/62c79479-dc7f-4cb2-8b37-164523dec936)


# MongoDB como  DB 
MongoDB puede ser más rápido en ciertas operaciones de lectura y escritura debido a su naturaleza de "documento" en lugar de "tabla". Esto le permite realizar consultas más rápidas y flexibles, especialmente cuando se trabaja con grandes volúmenes de datos que no requieren uniones complejas ni relaciones entre tablas.

Se complementa con caché y paginación, ya que en la consulta de un timeline, al tratarse de un orden basado en fechas, se puede filtrar por un período de tiempo y almacenar en caché estos resultados. Dado que los históricos no tienen mutaciones, el único cambio que puede presentarse es la modificación de las personas seguidas.

** collection user**
```
{
  "_id": ObjectId("605c72ef1532071f56b4fa12"),
  "name": "Alice",
  "username": "alice123",
  "following": [
    "bob456",
    "charlie789"
  ]
}
```

** collection tweet **
```
{
  "_id": ObjectId("..."),
  "userId": "1",
  "content": "Hello World",
  "createdAt": "2025-01-07T00:00:00Z"
}
```
