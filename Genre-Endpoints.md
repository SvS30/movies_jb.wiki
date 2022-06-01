# ‎Documentación de referencia de la API versión 1
- Inspirado por: [Shopify API docs style](https://shopify.dev/api/admin-rest/2022-04/resources/collect#post-collects)
- Template adoptado por: [azagniotov/beautiful.rest.api.docs.in.markdown.md](https://gist.github.com/azagniotov/a4b16faf0febd12efbc6c3d7370383a6)
- BASE URL: `api/v1/`
***
### Lista de géneros y sus películas.
<details>
 <summary><code>GET</code> <code><b>genres/</b></code></summary>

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
    "name": "Acción",
    "movies": [
        "Acción: John Wick (UN BUEN DÍA PARA MATAR) - 2014"
    ]
  },
  {
    ...
  },
]
```
#### Example cURL
> ```javascript
>  curl -X GET http://localhost/api/v1/genres/
> ```
</details>

### Crear un genero.
<details>
 <summary><code>POST</code> <code><b>genres/</b></code></summary>

#### Parameters
> | name | type | required |
> |---|---|---|
> | name | string | True |
#### Response
> | CODE | Description |
> |---|---|
> | 201 CREATED | Response: {} JSON |
> | 400 BAD REQUEST| Response: {} JSON |
##### Example
| 201 CREATED | 400 BAD REQUEST |
| --- | --- |
| <code>{ 'message': 'Genre created successfully', 'data': { ... } }</code> | <code>{ 'message': 'Error in saved to new Genre', 'errors': { ... } }</code> |

#### Example cURL
> ```javascript
>  curl -X POST -H "Content-Type: application/json" -d '{"name": "Aventura"}' http://localhost/api/v1/genres/
> ```
</details>

### Obtener un genero y sus películas.
<details>
 <summary><code>GET</code> <code><b>genres/{id}</b></code></summary>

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
| 200 OK | 404 NOT FOUND |
| --- | --- |
| <code>{ "name": "Acción", "movies": [ "Acción: John Wick (UN BUEN DÍA PARA MATAR) - 2014" ] }</code> | <code>{ 'message': 'Genre not found' }</code> |

#### Example cURL
> ```javascript
>  curl -X GET -H "Content-Type: application/json" http://localhost/api/v1/genres/{id}
> ```
</details>

### Actualizar parcialmente un genero.
<details>
 <summary><code>PUT</code> <code><b>genres/{id}</b></code></summary>

#### Parameters
> | name | type | required |
> |---|---|---|
> | id| int | True |
> | name | string | True |

#### Response
> | CODE | Description |
> |---|---|
> | 200 OK | Response: {} JSON |
> | 400 BAD REQUEST | Response: {} JSON |
> | 404 NOT FOUND | Response: {} JSON |
##### Example
| 201 CREATED | 400 BAD REQUEST | 404 NOT FOUND |
| --- | --- | --- |
| <code>{ 'message': 'Genre with ID:{id} was updated successfully', 'data': { ... } }</code> | <code>{ 'message': 'Error in update the genre with ID: {id}', 'errors': { ... } }</code> | <code>{ 'message': 'Genre not found' }</code> |

#### Example cURL
> ```javascript
>  curl -X PUT -H "Content-Type: application/json" -d '{"name": "Comedia"}' http://localhost/api/v1/genres/{id}
> ```
</details>

### Eliminar un genero.
<details>
 <summary><code>DEL</code> <code><b>genres/{id}</b></code></summary>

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
| <code>{ 'message': 'Genre with ID:{id} was deleted successfully' }</code> | <code>{ 'message': 'Genre not found' }</code> |

#### Example cURL
> ```javascript
>  curl -X DELETE -H "Content-Type: application/json" http://localhost/api/v1/genres/{id}
> ```
</details>