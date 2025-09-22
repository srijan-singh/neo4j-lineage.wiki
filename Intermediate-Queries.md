# Functions

## reduce()

What it does:

- Iterates through a list.
- Carries forward an accumulator value.
- At the end, returns the final accumulated value.

### Syntax:

```cypher
reduce(acc = initial, var IN list | expression)
```

**Examples:**

1. Summation
```cypher
RETURN reduce(accumulator = 0, iterator IN [1, 2, 3] | accumulator + iterator) AS total // returns 6
```

2. String Concatenation
```cypher
RETURN reduce(accumulator="Neo4j", iterator IN ["is", "super", "cool", "graph", "DB"] | accumulator + " " + iterator) AS stringConcat // returns Neo4j is super cool graph DB
```

3. Collecting Square
```cypher
RETURN reduce(accumulator = [], iterator IN [1, 2, 3, 4] | accumulator + iterator^2) AS squares // returns [1.0, 4.0, 9.0, 16.0]
```

## all()

What it does:

- Iterates through a list.
- Returns TRUE only if all elements satisfy a condition.

### Syntax

```cypher
all(iterator IN list WHERE conition)
```

**Examples:**

1. Find if all list members are Natural Number

```cypher
RETURN all(iterator IN [0, 1, 2, 3] WHERE iterator > 0) AS isNaturalNumber // returns false
```

```cypher
RETURN all(iterator IN [1, 2, 3] WHERE iterator > 0) AS isNaturalNumber // returns true
```

```cypher
RETURN all(iterator IN [1, 2, 3, 0] WHERE iterator > 0) AS isNaturalNumber //returns false
```