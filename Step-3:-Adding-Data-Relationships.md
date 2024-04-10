# Step 3: Adding Data Relationship

branch: https://github.com/jaywagnon/graphql101/tree/3_adding_relationships

The `Author` and `Book` data in our application have a one-to-many relationship.  GraphQL can include that relationship in the responses to queries.

## The GraphQL Schema

Simply add a field of the child type to the `type` definition of the parent.

For example:
```graphql
type Author {
    id: Int!
    name: String!
    books: [Book!]!
}

type Book {
    id: Int!
    name: String!
    author: Author!
}
```

## The Resolvers

As long as the data models in the application have the appropriate relationship annotations, the Spring GraphQL library will take care of the rest.  No need to change our resolvers!


## Give it a try!

With the changes above, start up the application.  Using your favorite HTTP client, send the following request to your application:

`POST - http://localhost:9000/graphql`

Body:
```graphql
query {
    getAuthors {
        id
        name
        books {
            name
       }
    }
}
```

The result should be a `200 - OK` response with the following JSON payload (trimmed for brevity):
```json
{
    "data": {
        "getAuthors": [
            {
                "id": 1,
                "name": "Jane Austen"
                     "books": [
                         {
                             "name": "Pride and Prejudice"
                         },
                         {
                             "name": "Persuasion"
                         }
                     ]
            },
            …
        ],
    }
}
```
