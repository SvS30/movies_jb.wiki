# ‎Documentación de referencia de la API versión 1
- Inspirado por: [Shopify API docs style](https://shopify.dev/api/admin-rest/2022-04/resources/collect#post-collects)
- Template adoptado por: [azagniotov/beautiful.rest.api.docs.in.markdown.md](https://gist.github.com/azagniotov/a4b16faf0febd12efbc6c3d7370383a6)
- BASE URL: `api/v1/`
***
### Asignar genero a una película.
<details>
  <summary><code>POST</code>  <code><b>genres/assignment-to-movie</b></code></summary>

#### Parameters
> | name | type | required |
> |---|---|---|
> | movie | int | True |
> | genre | int | True |
#### Response
> | CODE | Description |
> |---|---|
> | 201 CREATED | Response: {} JSON |
> | 400 BAD REQUEST | Response: {} JSON |
##### Example
| 201 CREATED | 400 BAD REQUEST |
| --- | --- |
| <code>{ 'message': 'Genre assigned at Movie successfully', 'data': { ... } }</code> | <code>{ 'message': 'Error assigning the genre to the movie', 'errors': { ... } }</code> |
#### Example cURL
> ```javascript
>  curl -X POST -H "Content-Type: application/json" -d '{ "movie": 1, "genre": 1 }' http://localhost/api/v1/genres/assignment-to-movie
> ```
</details>

### Actualizar genero a una película.
<details>
  <summary><code>PUT</code>  <code><b>genres/details/{id}</b></code></summary>

#### Parameters
> | name | type | required |
> |---|---|---|
> | movie | int | True |
> | genre | int | True |
#### Response
> | CODE | Description |
> |---|---|
> | 200 OK | Response: {} JSON |
> | 400 BAD REQUEST | Response: {} JSON |
> | 404 NOT FOUND | Response: {} JSON |
##### Example
| 201 CREATED | 400 BAD REQUEST | 404 NOT FOUND |
| --- | --- | --- |
| <code>{ 'message': 'The record with ID:{id} was updated successfully', 'data': { ... } }</code> | <code>{ 'message': 'Error in update the record with ID: {id}', 'errors': { ... } }</code> | <code>{ 'message': 'The record with ID:{id} not found' }</code> |
#### Example cURL
> ```javascript
>  curl -X PUT -H "Content-Type: application/json" -d '{ "movie": 1, "genre": 1 }' http://localhost/api/v1/genres/details/{id}
> ```
</details>

### Eliminar genero a una película.
<details>
  <summary><code>DEL</code>  <code><b>genres/details/{id}</b></code></summary>

#### Parameters
> | name | type | required |
> |---|---|---|
> | id | int | True |
#### Response
> | CODE | Description |
> |---|---|
> | 200 OK | Response: {} JSON |
> | 404 NOT FOUND | Response: {} JSON |
##### Example
| 200 OK | 404 NOT FOUND |
| --- | --- |
| <code>{ 'message': 'The record with ID:{id} was deleted successfully' }</code> | <code>{ 'message': 'The record with ID:{id} not found' }</code> |
#### Example cURL
> ```javascript
>  curl -X DELETE -H "Content-Type: application/json" http://localhost/api/v1/genres/details/{id}
> ```
</details>