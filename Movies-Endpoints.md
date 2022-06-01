# ‎Documentación de referencia de la API versión 1
- Inspirado por: [Shopify API docs style](https://shopify.dev/api/admin-rest/2022-04/resources/collect#post-collects)
- Template adoptado por: [azagniotov/beautiful.rest.api.docs.in.markdown.md](https://gist.github.com/azagniotov/a4b16faf0febd12efbc6c3d7370383a6)
- BASE URL: `api/v1/`
***
### Lista de películas con sus imágenes, géneros y reseñas.
<details>
 <summary><code>GET</code> <code><b>movies/</b></code></summary>

#### Parameters
> | name | type | required |
> |---|---|---|
> | None | -- | NO |
#### Response
> | CODE | Description |
> |---|---|
> | 200 OK | Response: {} JSON |
##### Example
```json
[
  {
    "title": "John Wick",
    "year": 2014,
    "resume": "John Wick, interpretado por Keanu Reeves (Matrix, Pactar con el diablo) es un antiguo asesino a sueldo...",
    "rating": 0.0,
    "count_reviews": 0,
    "images": [ ... ],
    "genres": [ ... ],
    "reviews": [ ... ]
  },
  {
    ...
  },
]
```
#### Example cURL
> ```javascript
>  curl -X GET http://localhost/api/v1/movies/
> ```
</details>

### Crear una película.
<details>
 <summary><code>POST</code> <code><b>movies/</b></code></summary>

#### Parameters
> | name | type | required |
> |---|---|---|
> | title | string | True |
> | year | int | True |
> | resume | string | True |
> | rating | double | False |
> | count_reviews | int| False |

#### Response
> | CODE | Description |
> |---|---|
> | 201 CREATED | Response: {} JSON |
> | 400 BAD REQUEST| Response: {} JSON |
##### Example
| 201 CREATED | 400 BAD REQUEST |
| --- | --- |
| <code>{ 'message': 'Movie created successfully', 'data': { ... } }</code> | <code>{ 'message': 'Error in saved to new movie', 'errors': { ... } }</code> | 

#### Example cURL
> ```javascript
>  curl -X POST -H "Content-Type: application/json" -d '{"title": "Piratas del Caribe: El Cofre de la Muerte", "year": 2006, "resume": "El siempre excéntrico pirata Jack Sparrow se enfrentará de manera súbita a su pasado..."}' http://localhost/api/v1/movies/
> ```
</details>

### Obtener una película con sus imágenes, géneros y reviews.
<details>
 <summary><code>GET</code> <code><b>movies/{id}</b></code></summary>

#### Parameters
> | name | type | required |
> |---|---|---|
> | id| int | True |

#### Response
> | CODE | Description |
> |---|---|
> | 200 OK | Response: {} JSON |
> | 404 NOT FOUND | Response: {} JSON |
##### Example
| 201 CREATED | 404 NOT FOUND |
| --- | --- |
| <code>{ 'title': 'Animales Fantasticos', ... }</code> | <code>{ 'message': 'Movie not found' }</code> |

#### Example cURL
> ```javascript
>  curl -X GET -H "Content-Type: application/json" http://localhost/api/v1/movies/{id}
> ```
</details>

### Actualizar parcialmente una película.
<details>
 <summary><code>PUT</code> <code><b>movies/{id}</b></code></summary>

#### Parameters
> | name | type | required |
> |---|---|---|
> | id| int | True |
> | title | string | Optional |
> | year | int | Optional |
> | resume | string | Optional |
> | rating | double | Optional |
> | count_reviews | int| Optional |

#### Response
> | CODE | Description |
> |---|---|
> | 200 OK | Response: {} JSON |
> | 400 BAD REQUEST | Response: {} JSON |
> | 404 NOT FOUND | Response: {} JSON |
##### Example
| 201 CREATED | 400 BAD REQUEST | 404 NOT FOUND |
| --- | --- | --- |
| <code>{ 'message': 'Movie with ID:{id} was updated successfully', 'data': { ... } }</code> | <code>{ 'message': 'Error in update the movie with ID: {id}', 'errors': { ... } }</code> | <code>{ 'message': 'Movie not found' }</code> |

#### Example cURL
> ```javascript
>  curl -X PUT -H "Content-Type: application/json" -d '{"title": "Piratas del Caribe: El Cofre del Hombre Muerto"}' http://localhost/api/v1/movies/{id}
> ```
</details>

### Eliminar una película
<details>
 <summary><code>DEL</code> <code><b>movies/{id}</b></code></summary>

#### Parameters
> | name | type | required |
> |---|---|---|
> | id| int | True |

#### Response
> | CODE | Description |
> |---|---|
> | 200 OK | Response: {} JSON |
> | 404 NOT FOUND | Response: {} JSON |
##### Example
| 201 CREATED | 404 NOT FOUND |
| --- | --- |
| <code>{ 'message': 'Movie with ID:{id} was deleted successfully' }</code> | <code>{ 'message': 'Movie not found' }</code> |

#### Example cURL
> ```javascript
>  curl -X DELETE -H "Content-Type: application/json" http://localhost/api/v1/movies/{id}
> ```
</details>