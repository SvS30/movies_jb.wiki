# ‎Documentación de referencia de la API versión 1
- Inspirado por: [Shopify API docs style](https://shopify.dev/api/admin-rest/2022-04/resources/collect#post-collects)
- Template adoptado por: [azagniotov/beautiful.rest.api.docs.in.markdown.md](https://gist.github.com/azagniotov/a4b16faf0febd12efbc6c3d7370383a6)
- BASE URL: `api/v1/`
***
### Crear una Review
<details>
  <summary><code>POST</code>  <code><b>user-actions/post-review</b></code></summary>

#### 📑 Parameters
> | name | type | required |
> |---|---|---|
> | user | integer | True |
> | movie | integer | True |
> | rating | double | True |
> | text | string | True |
#### 🔙 Response
> | CODE | Description |
> |---|---|
> | 201 CREATED | Response: {} JSON |
> | 400 BAD REQUEST | Response: {} JSON |
> | 500 INTERNAL SERVER ERROR | Response: {} JSON |
##### Example
| 201 CREATED | 400 BAD REQUEST | 500 INTERNAL SERVER ERROR |
| --- | --- | --- |
| <code>{ 'message': 'Review saved successfully at Movie with ID:{movie_id}', 'data': { ... } }</code> | <code>{ 'message': 'Error in saved the new review', 'errors': { ... } }</code> | <code>{ 'message': 'Error in updated the Movie's rating', 'errors': { ... } }</code>
#### Example CURL
> ```javascript
>  curl -X POST -H "Content-Type: application/json" -d '{"user": 1, "movie": 2, "rating": 4.0, "text": "The best movie!!"}' http://localhost/api/v1/user-actions/post-review
> ```
</details>

### Agregar una película a favoritos
<details>
  <summary><code>POST</code>  <code><b>user-actions/movie-favorite</b></code></summary>

#### 📑 Parameters
> | name | type | required |
> |---|---|---|
> | user | integer | True |
> | movie | integer | True |
#### 🔙 Response
> | CODE | Description |
> |---|---|
> | 201 CREATED | Response: {} JSON |
> | 400 BAD REQUEST | Response: {} JSON |
##### Example
| 201 CREATED | 400 BAD REQUEST |
| --- | --- |
| <code>{ 'message': 'Movie with ID:{movie_id} was add to User Favorite's with ID:{user_id}', 'data': { ... } }</code> | <code>{ 'message': "Error in added the Movie to User Favorite's", 'errors': { ... } }</code>
#### Example CURL
> ```javascript
>  curl -X POST -H "Content-Type: application/json" -d '{"user": 1, "movie": 2}' http://localhost/api/v1/user-actions/movie-favorite
> ```
</details>