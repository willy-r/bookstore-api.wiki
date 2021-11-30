# Introduction

This path is public and can be accessed from anywhere to do the following methods: `GET`, `POST`, `PATCH` and `DELETE`

## How to use with `fetch API`

You can use the **fetch API** to get informations about a specific book like in the example:

```js
fetch('https://bs-api-rest.herokuapp.com/api/book/1')
.then(res => res.json())
.then(data => console.log(data.book))
.catch(err => console.log(err.message));
```

## Routes

Here you'll find the routes available for the book path with description, parameters, examples of usage and the results.

### Gets all books

```http
GET /api/book/all
```

#### Results (JSON)

```json
{
  "error": false,
  "count": 1,
  "books": [
    {
      "id_livro": 1,
      "ISBN": "1234567891",
      "titulo": "Mussum Ipsum",
      "descricao": "Mussum Ipsum",
      "url_img": "https://m.media-amazon.com/images/I/51qnfeR7uCL.jpg",
      "preco": 69.69,
      "paginas": 666,
      "ano_publicacao": 2013,
      "id_editora": 1,
      "id_autor": 1
    }
  ]
}
```

***

### Gets book

```http
GET /api/book/{id}
```

#### Parameters

| Parameter | Type | Required | Description |
| :-------: | :--: | :------: | :---------: |
| `id` | `number` | `true` | ID of book to fetch |

#### Results (JSON)

> Using book id 1

```json
{
  "error": false,
  "book": {
    "id_livro": 1,
    "ISBN": "1234567891",
    "titulo": "Mussum Ipsum",
    "descricao": "Mussum Ipsum",
    "url_img": "https://m.media-amazon.com/images/I/51qnfeR7uCL.jpg",
    "preco": 69.69,
    "paginas": 666,
    "ano_publicacao": 2013,
    "id_editora": 1,
    "id_autor": 1
  }
}
```

***

### Creates book

```http
POST /api/book
```

#### Attributes

| Attribute | Type | Required | Description |
| :-------: | :--: | :------: | :---------: |
| `ISBN` | `string` | `true` | ISBN of the book, should have 10 or 13 characters |
| `titulo` | `string` | `true` | Title of the book, should have a maximum of 50 characters |
| `descricao` | `string` | `true` | Description of the book |
| `url_img` | `string` | `true` | Image URL of the book, should be a valid URL |
| `preco` | `number` | `true` | Price of the book, should be greater than 0 |
| `paginas` | `number` | `true` | Pages of the book, should be greater than 0 |
| `ano_publicacao` | `number` | `true` | Publication year of the book, shoud be a valid year in the format YYYY |
| `id_editora` | `number` | `true` | Publishing Company ID of the book |
| `id_autor` | `number` | `true` | Author ID of the book |

#### Results (JSON)

> Request

```json
{
  "ISBN": "1234567890",
  "titulo": "Livro Bacana",
  "descricao": "Este livro é muito bacana!",
  "url_img": "https://m.media-amazon.com/images/I/51qnfeR7uCL.jpg",
  "preco": 24.42,
  "paginas": 123,
  "ano_publicacao": 2021,
  "id_editora": 4,
  "id_autor": 4
}
```

> Response

```json
{
  "error": false,
  "msg": "Book was created successfully",
  "createdBook": {
    "id_livro": 11,
    "ISBN": "1234567890",
    "titulo": "Livro Bacana",
    "descricao": "Este livro é muito bacana!",
    "url_img": "https://m.media-amazon.com/images/I/51qnfeR7uCL.jpg",
    "preco": 24.42,
    "paginas": 123,
    "ano_publicacao": 2021,
    "id_editora": 4,
    "id_autor": 4
  }
}
```

***

### Updates book

```http
PATCH /api/book/{id}
```

#### Parameters

| Parameter | Type | Required | Description |
| :-------: | :--: | :------: | :---------: |
| `id` | `number` | `true` | ID of book to update |

#### Attributes

| Attribute | Type | Required | Description |
| :-------: | :--: | :------: | :---------: |
| `ISBN` | `string` | `false` | ISBN of the book, should have 10 or 13 characters |
| `titulo` | `string` | `false` | Title of the book, should have a maximum of 50 characters |
| `descricao` | `string` | `false` | Description of the book |
| `url_img` | `string` | `false` | Image URL of the book, should be a valid URL |
| `preco` | `number` | `false` | Price of the book, should be greater than 0 |
| `paginas` | `number` | `false` | Pages of the book, should be greater than 0 |
| `ano_publicacao` | `number` | `false` | Publication year of the book, shoud be a valid year in the format YYYY |

#### Results (JSON)

> Request: using book id 1

```json
{
  "titulo": "Livro Bacana Atualizado",
  "ano_publicacao": 2020,
}
```

> Response

```json
{
  "error": false,
  "msg": "Book was updated successfully",
  "updatedFields": {
    "titulo": "Livro Bacana Atualizado",
    "ano_publicacao": 2020
  },
  "bookId": 1
}
```

***

### Deletes book

```http
GET /api/book/{id}
```

#### Parameters

| Parameter | Type | Required | Description |
| :-------: | :--: | :------: | :---------: |
| `id` | `number` | `true` | ID of book to delete |

#### Results (JSON)

> Using book id 1

```json
{
  "error": false,
  "msg": "Book was deleted successfully",
  "bookId": 1
}
```