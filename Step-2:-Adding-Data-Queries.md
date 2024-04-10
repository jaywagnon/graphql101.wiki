# Step 2: Adding Data Queries

branch: https://github.com/jaywagnon/graphql101/tree/2_add_more_queries

Now that the GraphQL service is running, let's add more queries to retrieve the application's data.

## The GraphQL Schema

### Adding data types

The first task is to create `type` definitions for each data entity that the service will be returning.

Each `type` defines the fields that are available to be queried and the data type for each field.  It also defines whether the consumer should expect the values of those fields to be `null` or not.  A field that is never `null` will have an `!` at the end of the field name.

For example:
```graphql
type Author {
    id: Int!
    name: String!
}

type Book {
    id: Int!
    name: String!
}
```

These blocks define the `Author` and `Book` data types, each with an `id` and `name` field that are never `null`.

### Adding the queries

With the data types defined, we can add queries to the `Query` block to make them available to consumers.

For example:
```graphql
type Query {
    getAuthors: [Author!]!
    getAuthorById(id: Int!): Author

    getBooks: [Book!]!
    getBookById(id: Int!): Book
}
```

Each query definition includes the query name, any inputs that the consumer must provide when invoking the query, and the data type the query will return.  Collections are denoted with square braces (`[]`).  

The `getAuthors` and `getBooks` queries return non-null collections (the outer `!`) of non-null data objects (the inner `!`).

The `getAuthorById` and `getBookById` queries each take an integer `id` as input and return their respective object.  Note that the return type does not have a `!` meaning that the value may be `null`.


## The Resolvers

As before, we create a controller with annotated methods to resolve each query.

`~/src/main/com/octanner/graphql101/graphql/AuthorsResolver.java`
```java
@Controller
@RequiredArgsConstructor
public class AuthorsResolver {

   private final AuthorService authorService;

    @QueryMapping
    public List<Author> getAuthors() { return authorService.getAll(); }

    @QueryMapping
    public Author getAuthorById(@Argument Integer id) { return authorService.getById(id).get(); }
}
```

`~/src/main/com/octanner/graphql101/graphql/BooksResolver.java`
```java
@Controller
@RequiredArgsConstructor
public class BooksResolver {

   private final BookService bookService;

    @QueryMapping
    public List<Book> getBooks() { return bookService.getAll(); }

    @QueryMapping
    public Book getBookById(@Argument Integer id) { return bookService.getById(id).get(); }
}
```

## Give it a try!

With the changes above, start up the application.  Using your favorite HTTP client, send the following request to your application:

`POST - http://localhost:9000/graphql`

Body:
```graphql
query {
    getAuthors {
        id
        name
    }

    getBooks {
        id
        name
    }
}
```

> Note that we can ask for more than one query in a request!

The result should be a `200 - OK` response with the following JSON payload (trimmed for brevity):
```json
{
    "data": {
        "getAuthors": [
            {
                "id": 1,
                "name": "Jane Austen"
            },
            {
                "id": 2,
                "name": "Charles Dickens"
            },
            …
        ],
        "getBooks": [
            {
                "id": 1,
                "name": "Pride and Prejudice"
            },
            {
                "id": 2,
                "name": "Persuasion"
            },
            …
        ]
    }
}
```

### Requesting queries with inputs

TODO