# Character by ID (GraphQL)

This folder contains queries that fetch a single character by ID using the GraphQL field `character(id: ID!)`.  
We fetch IDs **1, 2, 3, 4** and save the exact API responses.

## Endpoint
Use the GraphQL endpoint provided by your task (if none is given, you can test with: `https://rickandmortyapi.com/graphql`).

## Fields requested
`id, name, status, species, type, gender`

## Example query
```graphql
query {
  character(id: 1) {
    id
    name
    status
    species
    type
    gender
  }
}
