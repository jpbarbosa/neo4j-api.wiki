# Delete Movies

### Test Cypher queries

```bash
code ./src/graphApi/movies.test.ts
```

```ts
...

describe('moviesApi', () => {
  ...

  it('should delete The Godfather', async () => {
    const result = await moviesApi(session).deleteMovies({
      titles: ['The Godfather'],
    });

    const resultStats = result.summary.counters.updates();
    expect(resultStats.nodesDeleted).toBe(1);

    const movies = await moviesApi(session).getMovies({
      titles: ['The Godfather'],
    });
    expect(movies).toHaveLength(0);
  });
});
```

```bash
npm test -- --watch # Should fail
```

### Types

```bash
code ./src/types/movies.ts
```

```ts
...

export type DeleteMoviesParams = {
  titles: string[];
};
```

### API Methods

```bash
code ./src/graphApi/movies.ts
```

```ts
import { Session } from 'neo4j-driver';
import {
  deleteMovies,
  getMovies,
  upsertMovies,
  upsertMoviesActors,
  upsertMoviesReviewers,
} from '../cyphers/movies';
import { DeleteMoviesParams, GetMoviesParams, Movie, UpsertMovieParams } from '../types/movies';

export const moviesApi = (session: Session) => ({
  ...
  deleteMovies: async (params: DeleteMoviesParams = { titles: [] }) => {
    const result = await session.run(deleteMovies, params);
    return result;
  },
});
```

### Cyphers

```bash
code ./src/cyphers/movies/index.ts
```

```ts
...
export const deleteMovies = cypherFromFile('deleteMovies');
```

```bash
code ./src/cyphers/movies/deleteMovies.cypher
```

```cypher
MATCH (movie:Movie)
WHERE movie.title IN ($titles)
DETACH DELETE movie
RETURN $titles AS titles
```

### Test Result

```bash
npm test -- --watch # Should pass
```

```
Determining test suites to run...
Neo4j container found at localhost:55001
 PASS  src/graphApi/movies.test.ts
  moviesApi
    ✓ should create 2 movies (46 ms)
    ✓ should get the 2 movies previously created (9 ms)
    ✓ should get only The Godfather (6 ms)
    ✓ should add one actor and one reviewer to The Godfather (22 ms)
    ✓ should remove one actor and one reviewer from The Godfather (20 ms)
    ✓ should update The Godfather tagline (19 ms)
    ✓ should not create any data when an error occurs in the transaction (13 ms)
    ✓ should delete The Godfather (24 ms)

Test Suites: 1 passed, 1 total
Tests:       8 passed, 8 total
Snapshots:   0 total
Time:        0.404 s
Ran all test suites related to changed files.
```

### Commit

```bash
git add .
git commit -m "Delete Movies"
```

### Next step

[Express Endpoints](08-Express-Endpoints)
