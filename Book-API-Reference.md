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

#### Results (**JSON**)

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

### Gets book

```http
GET /api/book/{id}
```

| Parameter | Type | Required | Description |
| :-------: | :--: | :------: | :---------: |
| `id` | `number` | `true` | ID of book to fetch |

#### Results (JSON)

Using book id 1:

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
