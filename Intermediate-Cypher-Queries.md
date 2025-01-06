## Filtering Queries

### Null

```
MATCH (m:Movie)
WHERE
m.tmdbId IS NULL
RETURN m
```

### Range Query
```
MATCH (p:Person)
WHERE p:Actor AND p:Director
AND  1950 <= p.born.year < 1960
RETURN p.name, labels(p), p.born
```

### List Inclusion
```
MATCH (m:Movie) 
WHERE "German" IN m.languages
RETURN count(m)
```

### String

#### STARTS WITH (Case Sensitive)

```
MATCH (p:Person)
WHERE p.name STARTS WITH 'Robert'
RETURN p.name
```
#### STARTS WITH (Case Insensitive)

```
MATCH (m:Movie)
WHERE toUpper(m.title) STARTS WITH 'LIFE IS'
RETURN m.title
```

#### CONTAINS

```
MATCH (p:Person)-[r]->(m:Movie)
WHERE toLower(r.role) CONTAINS "dog"
RETURN p.name, r.role, m.title
```