# Step 1: Creating the Basic GraphQL Schema

branch: https://github.com/jaywagnon/graphql101/tree/1_create_basic_graphql_schema

## Components
There are three components to a Spring GraphQL service:

1. A GraphQL schema file located at `~/src/main/resources/schema.graphqls`.
1. The schema file includes a `schema` block.
1. The schema file includes a `type Query` block with at least one query defined.

The `schema.graphqls` file defines all of data types and fields that are available from the service and what can be done to that data.

The Spring GraphQL schema process must find at least on query in the `type Query` block or an error will be thrown.  For our first query, we will add a simple health check query that always returns `true`.

For example:
```graphql
schema {
    query: Query
}

type Query {
    "Simply returns 'true'."
    healthCheck: Boolean!
}
```



