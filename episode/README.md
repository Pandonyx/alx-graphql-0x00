# Episode by ID (Rick & Morty GraphQL)

**Endpoint:** https://rickandmortyapi.com/graphql

## Goal
Use the `episode(id: ID!)` field to fetch a specific episode.  
Return fields: `id, name, air_date, episode`.

## Files
- `episode-id-1.graphql` … `episode-id-4.graphql` — GraphQL queries
- `episode-id-1-output.json` … `episode-id-4-output.json` — exact API responses

## Example Query
```graphql
query {
  episode(id: 1) {
    id
    name
    air_date
    episode
  }
}
