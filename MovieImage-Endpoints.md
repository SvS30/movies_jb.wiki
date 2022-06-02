# ‎Documentación de referencia de la API versión 1
- Inspirado por: [Shopify API docs style](https://shopify.dev/api/admin-rest/2022-04/resources/collect#post-collects)
- Template adoptado por: [azagniotov/beautiful.rest.api.docs.in.markdown.md](https://gist.github.com/azagniotov/a4b16faf0febd12efbc6c3d7370383a6)
- BASE URL: `api/v1/`
***
### Subir una imagen a una película.
<details>
  <summary><code>POST</code>  <code><b>movies/upload-image</b></code></summary>

#### Parameters
> | name | type | required |
> |---|---|---|
> | path | string | True |
> | movie | int | True |
> | is_feature | integer | True |
#### Response
> | CODE | Description |
> |---|---|
> | 201 CREATED | Response: {} JSON |
> | 400 BAD REQUEST | Response: {} JSON |
##### Example
| 201 CREATED | 400 BAD REQUEST |
| --- | --- |
| <code>{ 'message': "Image saved successfully at Movie with ID:{movie_id}", 'data': { ... } }</code> | <code>{ 'message': 'Error in saved the new image', 'errors': { ... } }</code> |
</details>

### Eliminar una imagen de una película.
<details>
  <summary><code>DEL</code>  <code><b>movies/image/{id}</b></code></summary>

#### Parameters
> | name | type | required |
> |---|---|---|
> | None | -- | -- |
#### Response
> | CODE | Description |
> |---|---|
> | 200 OK | Response: {} JSON |
> | 400 NOT FOUND | Response: {} JSON |
##### Example
| 200 OK | 400 NOT FOUND |
| --- | --- |
| <code>{ 'message': "Movie's image with ID:{id} was deleted successfully" }</code> | <code>{ 'message': "Movie's image not found" }</code> |
#### Example cURL
> ```javascript
>  curl -X  DELETE http://localhost/api/v1/movies/image/{id}
> ```
</details>