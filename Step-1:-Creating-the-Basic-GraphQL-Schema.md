# Step 1: Creating the Basic GraphQL Schema

branch: https://github.com/jaywagnon/graphql101/tree/1_create_basic_graphql_schema

## The GraphQL Schema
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

## The Resolver

The Spring GraphQL library will automatically load the `schema.graphqls` file and try to match each `Query` to a controller method annotated with the `@QueryMapping` annotation.  By default, it will look for a method with the same name as the `Query` name.

For our `healthCheck` query, we create a new controller class with that method:

`~/src/main/com/octanner/graphql101/graphql/GraphQLQueryResolver.java`
```java
@Controller
public class GraphQLQueryResolver {

    @QueryMapping
    public Boolean healthCheck() {
        return true;
    }
}
```

## Give it a try!

We can now give our GraphQL service a try!

With the changes above, start up the application.  Using your favorite HTTP client, send the following request to your application:

`POST - http://localhost:9000/graphql`

Body:
```graphql
query {
    healthCheck
}
```

The result should be a `200 - OK` response with the following JSON payload:
```json
{
    "data": {
        "healthCheck": true
    }
}
```
